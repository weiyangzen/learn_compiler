# Research: sources/linux/arch/riscv/kernel/probes/rethook.c

## Purpose
This file provides RISC-V probe and instrumentation support in `sources/linux/arch/riscv/kernel/probes/rethook.c`. Generic return hook for riscv. This is called from arch_rethook_trampoline() unsigned long __used arch_rethook_trampoline_callback(struct pt_regs *regs) { return rethook_trampoline_handler(regs, regs->s0);

## Important APIs/Data Structures
Top-level routines include `arch_rethook_trampoline_callback`, `arch_rethook_prepare`.

## Control Flow
Top-level flow is organized around `arch_rethook_trampoline_callback`, `arch_rethook_prepare`, with the remaining helpers covering subordinate paths and validation steps.

## Dependencies
Primary headers: `<linux/kprobes.h>`, `<linux/rethook.h>`, `"rethook.h"`.

## Integration Points
Within the allowed subset, `arch_rethook_trampoline_callback` is referenced by `rethook.h`, `rethook_trampoline.S`; `arch_rethook_prepare` is referenced by `rethook.h`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
