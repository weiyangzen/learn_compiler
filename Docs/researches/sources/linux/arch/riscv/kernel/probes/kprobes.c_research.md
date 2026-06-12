# Research: sources/linux/arch/riscv/kernel/probes/kprobes.c

## Purpose
This file provides RISC-V probe and instrumentation support in `sources/linux/arch/riscv/kernel/probes/kprobes.c`, centered on `arch_prepare_ss_slot` and the related helpers in the same translation unit.

## Important APIs/Data Structures
Top-level routines include `arch_prepare_ss_slot`, `arch_prepare_simulate`, `arch_simulate_insn`, `arch_check_kprobe`, `arch_prepare_kprobe`, `arch_arm_kprobe`, `arch_disarm_kprobe`, `arch_remove_kprobe`. Important type declarations include `struct kprobe_ctlblk *kcb = get_kprobe_ctlblk();`; `struct pt_regs *regs)`; `struct pt_regs *regs)`; `struct pt_regs *regs,`; `struct kprobe_ctlblk *kcb, int reenter)`; `struct pt_regs *regs,`.

## Control Flow
Top-level flow is organized around `arch_prepare_ss_slot`, `arch_prepare_simulate`, `arch_simulate_insn`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases. Trap and exception wrappers preserve entry/exit invariants around the main body.

## Dependencies
Primary headers: `<linux/kprobes.h>`, `<linux/extable.h>`, `<linux/slab.h>`, `<linux/stop_machine.h>`, `<linux/vmalloc.h>`, `<asm/ptrace.h>`, `<linux/uaccess.h>`, `<asm/sections.h>`, `<asm/cacheflush.h>`, `<asm/bug.h>`, ....

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
