# Research: sources/linux/arch/riscv/kernel/probes/uprobes.c

## Purpose
This file provides RISC-V probe and instrumentation support in `sources/linux/arch/riscv/kernel/probes/uprobes.c`, centered on `is_swbp_insn` and the related helpers in the same translation unit.

## Important APIs/Data Structures
Top-level routines include `is_swbp_insn`, `is_trap_insn`, `uprobe_get_swbp_addr`, `arch_uprobe_analyze_insn`, `arch_uprobe_pre_xol`, `arch_uprobe_post_xol`, `arch_uprobe_xol_was_trapped`, `arch_uprobe_skip_sstep`. Important type declarations include `struct uprobe_task *utask = current->utask;`; `struct uprobe_task *utask = current->utask;`; `struct uprobe_task *utask = current->utask;`; `struct pt_regs *regs)`; `struct pt_regs *regs)`.

## Control Flow
Top-level flow is organized around `is_swbp_insn`, `is_trap_insn`, `uprobe_get_swbp_addr`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases. Trap and exception wrappers preserve entry/exit invariants around the main body.

## Dependencies
Primary headers: `<linux/highmem.h>`, `<linux/ptrace.h>`, `<linux/uprobes.h>`, `<asm/insn.h>`, `"decode-insn.h"`.

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
