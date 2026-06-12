# Research: sources/linux/arch/riscv/kernel/probes/simulate-insn.c

## Purpose
This file provides RISC-V probe and instrumentation support in `sources/linux/arch/riscv/kernel/probes/simulate-insn.c`. 31    30       21    20     19        12 11 7 6      0 imm [20] | imm[10:1] | imm[11] | imm[19:12] | rd | opcode 1         10          1           8       5    JAL/J

## Important APIs/Data Structures
Top-level routines include `rv_insn_reg_get_val`, `rv_insn_reg_set_val`, `simulate_jal`, `simulate_jalr`, `simulate_auipc`, `simulate_branch`, `simulate_c_j`, `simulate_c_jr_jalr`.

## Control Flow
Top-level flow is organized around `rv_insn_reg_get_val`, `rv_insn_reg_set_val`, `simulate_jal`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases.

## Dependencies
Primary headers: `<linux/bitops.h>`, `<linux/kernel.h>`, `<linux/kprobes.h>`, `"decode-insn.h"`, `"simulate-insn.h"`.

## Integration Points
Within the allowed subset, `simulate_jal` is referenced by `simulate-insn.h`; `simulate_jalr` is referenced by `simulate-insn.h`; `simulate_auipc` is referenced by `simulate-insn.h`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
