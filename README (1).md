# Micro51 — 8051-Inspired 8-Bit Microcontroller

![HDL](https://img.shields.io/badge/HDL-Verilog-blue) ![Vivado](https://img.shields.io/badge/Vivado-2025.2-orange) ![FPGA](https://img.shields.io/badge/FPGA-Artix--7-blue) ![Verification](https://img.shields.io/badge/Verification-2981%20checks%20passed-brightgreen) ![Timing](https://img.shields.io/badge/Internal%20timing-100%20MHz-brightgreen)

**From executing instructions on a microcontroller to designing the hardware that executes them.**

Micro51 is a synthesizable, multi-cycle 8-bit processor inspired by the Intel MCS-51 (8051) architecture, developed in Verilog HDL and implemented in AMD/Xilinx Vivado 2025.2 for an Artix-7 FPGA (`xc7a35tcpg236-1`).

The project began after a hands-on session with an 8051 microcontroller trainer kit. Rather than building another application on an existing microcontroller, I wanted to understand how instruction fetching, decoding, arithmetic, memory access and branching are implemented in digital hardware.

Micro51 covers the RTL design flow from individual module verification through processor integration, regression testing, synthesis, placement and routing, and post-implementation analysis. All development and implementation runs were performed using a laptop; no physical FPGA board was programmed.

## Results at a glance

| Metric | Result |
| --- | ---: |
| Automated verification checks passed | **2,981 / 2,981** |
| Self-checking testbenches | 8 |
| Supported opcode encodings / instruction forms | 73 / 24 |
| Opcode values tested | 256 / 256 |
| Internal clock constraint met | **100 MHz** |
| Worst setup slack / hold slack | +0.428 ns / +0.200 ns |
| Physical Slice LUTs / flip-flops | 736 / 1,097 |
| Fully routed nets / routing errors | 1,849 / 0 |
| Estimated total FPGA on-chip power | 77 mW |

These results describe the tested RTL and the implemented fixed-ROM demonstration configuration, not a production-ready or physically validated 8051 replacement.

## Architecture

Micro51 uses separate program and data address spaces (Harvard-style architecture). The processor core exposes an external combinational program-memory interface, while the demonstration top module connects it to a fixed ROM.

```mermaid
flowchart TD
    PC[16-bit Program Counter] -->|Address| ROM[256-byte Program ROM]
    ROM -->|Instruction byte and valid| CU[Six-state Control FSM]
    CU -->|Latched opcode| DEC[Instruction Decoder]
    DEC -->|Instruction ID and length| CU
    DEC -->|ALU operation and register index| DP[Datapath Control]
    CU -->|Execute and commit| DP
    CU -->|Increment or load| PC
    DP --> REG[Accumulator and R0-R7]
    REG --> ALU[8-bit ALU]
    DP -->|Operand selection| ALU
    ALU -->|Result| DP
    DP <-->|Read and write| RAM[128-byte Data RAM]
    DP --> CY[Carry Register]
    CY --> ALU
    DP --> GPIO[8-bit Port 1 Output Latch]
    CU --> FAULT[Fault and TRAP State]
```

### Technical specifications

| Component | Implementation |
| --- | --- |
| Datapath | 8-bit |
| Program counter | 16-bit, reset, hold, increment and address load |
| Program ROM | 256 × 8 bits, combinational read, valid address `0000H–00FFH` |
| Data RAM | 128 × 8 bits, combinational read, synchronous write and full-array reset |
| Registers | One 8-bit accumulator and one bank of eight 8-bit registers |
| ALU | ADD, ADDC, SUBB, AND, OR, XOR, INC, DEC |
| Control | FETCH, DECODE, OPERAND1, OPERAND2, EXECUTE, TRAP |
| Status | Carry/borrow register; internal zero detection |
| GPIO | 8-bit output latch, reset value `FFH` |
| Fault handling | Unsupported opcodes, invalid program fetches and unsupported direct SFR accesses |
| Reset | Synchronous, active high |

One-, two- and three-byte instructions normally require three, four and five clock cycles, respectively. This is Micro51-specific timing, not original 8051 cycle timing. The program counter advances one byte per valid fetch in the integrated core.

### Direct address mapping

| Address | Meaning |
| --- | --- |
| `00H–07H` | Register aliases R0–R7 |
| `08H–7FH` | Data RAM |
| `90H` | Port 1 output latch |
| `E0H` | Accumulator |
| Other addresses `80H–FFH` | Unsupported; execution enters TRAP |

The physical RAM array contains 128 bytes; its first eight entries are bypassed by the core's direct-address register aliases. Carry is updated on ADD, ADDC and SUBB, while INC, DEC and the supported logical instructions preserve it.

## Supported instruction subset

The decoder recognizes 73 opcode encodings across the following 24 instruction forms. `Rn` denotes R0–R7, `#data` denotes an immediate byte and `rel` denotes a signed relative displacement.

| Instruction | Opcode (hex) | Bytes |
| --- | --- | ---: |
| `NOP` | 00 | 1 |
| `MOV A,#data` | 74 | 2 |
| `MOV Rn,#data` | 78–7F | 2 |
| `MOV A,Rn` | E8–EF | 1 |
| `MOV Rn,A` | F8–FF | 1 |
| `MOV direct,A` | F5 | 2 |
| `MOV A,direct` | E5 | 2 |
| `ADD A,#data` | 24 | 2 |
| `ADD A,Rn` | 28–2F | 1 |
| `ADDC A,#data` | 34 | 2 |
| `ADDC A,Rn` | 38–3F | 1 |
| `SUBB A,#data` | 94 | 2 |
| `SUBB A,Rn` | 98–9F | 1 |
| `ANL A,#data` | 54 | 2 |
| `ORL A,#data` | 44 | 2 |
| `XRL A,#data` | 64 | 2 |
| `INC A` | 04 | 1 |
| `DEC A` | 14 | 1 |
| `SJMP rel` | 80 | 2 |
| `JZ rel` | 60 | 2 |
| `JNZ rel` | 70 | 2 |
| `LJMP addr16` | 02 | 3 |
| `DJNZ Rn,rel` | D8–DF | 2 |
| `CLR A` | E4 | 1 |

The other 183 opcode values are unsupported by Micro51; they are not necessarily illegal on a commercial 8051. Unsupported instructions enter a persistent TRAP state until reset.

## Demonstration program

The fixed program ROM contains this assembly program using genuine 8051 instruction encodings:

```asm
MOV A,#06H
MOV R0,#04H
ADD A,R0
INC A
MOV 20H,A
MOV A,20H
MOV P1,A
LOOP: SJMP LOOP
```

The program calculates `6 + 4 + 1 = 11 (0BH)`, writes the result to RAM, reads it back and transfers it to Port 1. The processor then repeats the final branch instruction.

| Signal | Expected and observed integration result |
| --- | --- |
| Accumulator | `0BH` |
| R0 | `04H` |
| RAM address `20H` | `0BH` |
| Port 1 | `0BH` (`00001011`) |
| PC after loop instruction commits | `000CH` |
| Carry / fault | `0 / 0` |

The `retired` output is a combinational execute/commit enable sampled before the rising edge that commits an instruction; it is not a registered post-retirement pulse.

## Functional verification

Individual modules were tested before integration. Processor-level regression uses a test-only ROM to supply different instruction sequences to `micro51_core`, independently of the fixed demonstration ROM in `micro51_top`.

| Testbench | Checks passed | Failed |
| --- | ---: | ---: |
| `tb_micro51_alu` | 16 | 0 |
| `tb_micro51_regs` | 37 | 0 |
| `tb_micro51_pc` | 24 | 0 |
| `tb_micro51_memory` | 776 | 0 |
| `tb_micro51_decoder` | 256 | 0 |
| `tb_micro51_control` | 268 | 0 |
| `tb_micro51_top` | 20 | 0 |
| `tb_micro51_verify` | 1,584 | 0 |
| **Total** | **2,981** | **0** |

The final regression comprises 283 scenarios and 1,584 checks: 283 reset checks, 907 instruction-retirement checks, 197 fault checks and 197 fault-retention checks. It exercises supported and unsupported opcodes, carry/borrow handling, register aliases, RAM and GPIO accesses, branches, invalid fetches and reset recovery. Expected architectural snapshots were generated using a separate Python instruction-level reference model.

Reported Vivado regression result:

```text
MICRO51 CORE REGRESSION STARTED
------------------------------
TOTAL TESTS : 1584
PASSED      : 1584
FAILED      : 0
MICRO51 CORE REGRESSION: ALL TESTS PASSED
```

All 256 opcode input values were tested. This is opcode-input coverage, not exhaustive operand, state, code or formal verification coverage. Cumulative checks include overlapping objectives across testbenches.

## FPGA implementation results

**Tool:** Vivado 2025.2  
**Device:** Artix-7 `xc7a35tcpg236-1`  
**Design top:** `micro51_top`  
**Clock constraint:** 10 ns (100 MHz)

### Resource utilization

| Resource | Used | Available | Utilization |
| --- | ---: | ---: | ---: |
| Slice LUTs | 736 | 20,800 | 3.54% |
| Flip-flops | 1,097 | 41,600 | 2.64% |
| Slices | 429 | 8,150 | 5.26% |
| Block RAM tiles | 0 | 50 | 0% |
| DSP blocks | 0 | 90 | 0% |
| Bonded I/O | 40 | 106 | 37.74% |
| Global clock buffers | 1 | 32 | 3.13% |

The resettable RAM array contributes to flip-flop-based storage. The top-level debug outputs account for much of the I/O usage. Resource figures apply to the fixed-ROM implementation and may change if the core is implemented with a different program-memory interface.

### Post-route timing

| Metric | Result |
| --- | ---: |
| Worst Negative Slack (WNS) | +0.428 ns |
| Total Negative Slack (TNS) | 0.000 ns |
| Worst Hold Slack (WHS) | +0.200 ns |
| Total Hold Slack (THS) | 0.000 ns |
| Worst Pulse Width Slack (WPWS) | +4.500 ns |
| Setup / hold failing endpoints | 0 / 0 |
| Unconstrained internal endpoints | 0 |

The specified internal timing constraints were met. The worst setup path has a 9.454 ns data-path delay, including 2.765 ns logic delay and 6.689 ns routing delay. Routing accounts for approximately 70.75% of this delay, making it an interesting target for future optimization. The 100 MHz result is a static timing result, not a measured maximum operating frequency.

### Power and routing

| Metric | Result |
| --- | ---: |
| Total estimated on-chip power | 77 mW |
| Static power | 70 mW |
| Dynamic power | 7 mW |
| Power estimate confidence | Medium |
| Total logical nets | 2,090 |
| Routable nets | 1,849 |
| Fully routed nets | 1,849 |
| Routing errors | 0 |

Power figures are vectorless Vivado estimates, not physical measurements. No claim of measured energy efficiency is made.

## Repository organization

Suggested layout for the original project sources and supporting evidence:

```text
Micro51/
├── README.md
├── rtl/
│   ├── micro51_alu.v
│   ├── micro51_regs.v
│   ├── micro51_pc.v
│   ├── micro51_rom.v
│   ├── micro51_ram.v
│   ├── micro51_decoder.v
│   ├── micro51_control.v
│   ├── micro51_gpio.v
│   ├── micro51_core.v
│   └── micro51_top.v
├── tb/
│   ├── tb_micro51_alu.v
│   ├── tb_micro51_regs.v
│   ├── tb_micro51_pc.v
│   ├── tb_micro51_memory.v
│   ├── tb_micro51_decoder.v
│   ├── tb_micro51_control.v
│   ├── tb_micro51_top.v
│   └── tb_micro51_verify.v
├── constraints/
│   └── micro51_timing.xdc
├── reports/
│   ├── utilization.rpt
│   ├── timing_summary.rpt
│   ├── power.rpt
│   ├── route_status.rpt
│   ├── drc.rpt
│   └── methodology.rpt
└── screenshots/
```

## Getting started with Vivado

### Requirements

- AMD/Xilinx Vivado 2025.2 with Artix-7 device support.
- All RTL modules and testbenches listed above.
- A physical FPGA board is not needed for simulation, synthesis or implementation analysis.

### Create a project

1. Create a new RTL project in Vivado and select `xc7a35tcpg236-1` as the part.
2. Add the files from `rtl/` as **Design Sources** and the files from `tb/` as **Simulation Sources**.
3. Add `constraints/micro51_timing.xdc` as a **Constraints** file.
4. Set `micro51_top` as the design top.

The timing constraint is:

```tcl
create_clock -name sys_clk -period 10.000 [get_ports clk]
```

### Run the integration simulation

In the Tcl Console of the open project:

```tcl
catch {close_sim}
set_property top micro51_top [get_filesets sources_1]
set_property top tb_micro51_top [get_filesets sim_1]
set_property xsim.simulate.runtime 2000ns [get_filesets sim_1]
update_compile_order -fileset sources_1
update_compile_order -fileset sim_1
launch_simulation
```

Expected result: 20 checks passed; final Port 1 value `0BH`.

### Run the full processor regression

```tcl
catch {close_sim}
set_property top tb_micro51_verify [get_filesets sim_1]
set_property xsim.simulate.runtime 500000ns [get_filesets sim_1]
update_compile_order -fileset sim_1
launch_simulation
```

Expected result: 1,584 checks passed, zero failures. To run the other testbenches individually, change the simulation top and runtime as follows:

| Simulation top | Runtime |
| --- | --- |
| `tb_micro51_alu` | 1000ns |
| `tb_micro51_regs` | 1000ns |
| `tb_micro51_pc` | 1000ns |
| `tb_micro51_memory` | 5000ns |
| `tb_micro51_decoder` | 5000ns |
| `tb_micro51_control` | 50000ns |

If necessary, run `run all` from the active simulator to reach the test summary. For stale simulation or process-launch failures, close simulation and use `reset_simulation -mode behavioral sim_1` before relaunching.

### Synthesize and implement

1. Close simulation and confirm the design top is `micro51_top`.
2. Open **Elaborated Design → Schematic** to inspect the RTL hierarchy.
3. Select **Run Synthesis**, then **Open Synthesized Design**.
4. Select **Run Implementation**, then **Open Implemented Design**.
5. Review the post-route timing, utilization, power, routing and DRC reports.

To export reports from the open implemented design:

```tcl
file mkdir reports
report_utilization -file reports/utilization.rpt
report_timing_summary -report_unconstrained -file reports/timing_summary.rpt
report_power -file reports/power.rpt
report_route_status -file reports/route_status.rpt
report_drc -file reports/drc.rpt
report_methodology -file reports/methodology.rpt
```

The report paths are relative to Vivado's current working directory. Move the generated reports into the repository's `reports/` folder as needed. The documented flow is based on the completed Vivado project; results can vary with tool settings, version and changes to the RTL.

## Known limitations and hardware sign-off

Micro51 is a selected 8051 instruction subset, not a complete instruction-compatible or cycle-compatible implementation. The full PSW, additional register banks, stack, interrupts, timers, UART and original 8051 electrical GPIO behavior are outside the current scope.

The implementation reports contain the following outstanding board-level issues:

| Rule | Status |
| --- | --- |
| NSTD-1 | Critical warning: I/O standards not assigned |
| UCIO-1 | Critical warning: package pin locations not assigned |
| CFGBVS-1 | Warning: configuration voltage properties missing |
| TIMING-18 | 39 warnings: one input delay and 38 output delays missing |

The internal clock constraint is met and all routable nets are routed. External I/O timing closure, board-specific constraints, post-route functional verification and physical FPGA validation remain pending. Do not suppress the electrical DRC warnings to generate a bitstream; use the actual target board's schematic, pinout and electrical constraints before hardware deployment.

## Future improvements

- Introduce programmable program memory and a loading interface.
- Explore BRAM-based data memory and adapt the FSM to synchronous reads.
- Optimize the critical datapath and compare timing/resource results.
- Extend instruction support and implement additional PSW functionality.
- Add UART, timers and interrupts.
- Use simulation-based switching activity for more representative power estimation.
- Perform post-route simulation and physical FPGA validation.

## Author

**Vishnu S** — B.E. Electronics and Communication Engineering

Areas of interest: RTL design, VLSI, digital design, processor architecture, FPGA implementation and design verification.

Technical feedback and suggestions for future improvements are welcome.
