# Research: sources/linux/arch/riscv/kernel/probes/simulate-insn.h

## Purpose
This file provides RISC-V probe and instrumentation support in `sources/linux/arch/riscv/kernel/probes/simulate-insn.h`. #ifndef _RISCV_KERNEL_PROBES_SIMULATE_INSN_H #define _RISCV_KERNEL_PROBES_SIMULATE_INSN_H #include <asm/insn.h> #define RISCV_INSN_REJECTED(name, code)					\ do {								\ if (riscv_insn_is_##name(code)) {			\

## Important APIs/Data Structures
Key macros include `#define _RISCV_KERNEL_PROBES_SIMULATE_INSN_H`; `#define RISCV_INSN_REJECTED(name, code)					\`; `#define RISCV_INSN_SET_SIMULATE(name, code)				\`.

## Control Flow
Most of the logic is expressed through definitions, declarations, or registration metadata rather than a long sequence of top-level functions.

## Dependencies
Primary headers: `<asm/insn.h>`.

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
