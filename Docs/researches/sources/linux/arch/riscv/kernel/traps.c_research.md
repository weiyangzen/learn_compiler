# Research: sources/linux/arch/riscv/kernel/traps.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/traps.c`. The user space code from other tasks cannot be accessed. if (regs != task_pt_regs(current)) return -EPERM;

## Important APIs/Data Structures
Top-level routines include `copy_code`, `dump_instr`, `die`, `do_trap`, `do_trap_error`, `do_trap_insn_illegal`, `do_trap_misaligned`, `do_trap_load_misaligned`. Important type declarations include `struct task_struct *tsk = current;`; `enum misaligned_access_type {`; `struct pt_regs *old_regs;`.

## Control Flow
Top-level flow is organized around `copy_code`, `dump_instr`, `die`, with the remaining helpers covering subordinate paths and validation steps. User-context paths validate and stage data before writing back into live task or register state. Trap and exception wrappers preserve entry/exit invariants around the main body.

## Dependencies
Primary headers: `<linux/cpu.h>`, `<linux/kernel.h>`, `<linux/init.h>`, `<linux/irqflags.h>`, `<linux/randomize_kstack.h>`, `<linux/sched.h>`, `<linux/sched/debug.h>`, `<linux/sched/signal.h>`, `<linux/signal.h>`, `<linux/kdebug.h>`, ....

## Integration Points
Within the allowed subset, `die` is referenced by `signal.c`.

## Risks
User memory marshaling is a key risk area; layout drift or partial-copy handling bugs can corrupt architectural state or return the wrong fault mode. The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
