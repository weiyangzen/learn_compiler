# Research: sources/linux/arch/riscv/kernel/probes/rethook.h

## Purpose
This file provides RISC-V probe and instrumentation support in `sources/linux/arch/riscv/kernel/probes/rethook.h`. #ifndef __RISCV_RETHOOK_H #define __RISCV_RETHOOK_H unsigned long arch_rethook_trampoline_callback(struct pt_regs *regs); void arch_rethook_prepare(struct rethook_node *rhn, struct pt_regs *regs, bool mcount);

## Important APIs/Data Structures
Key macros include `#define __RISCV_RETHOOK_H`.

## Control Flow
Most of the logic is expressed through definitions, declarations, or registration metadata rather than a long sequence of top-level functions.

## Dependencies
The file relies on assembler directives, shell context, or Kbuild/Kconfig state more than ordinary C include dependencies.

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
