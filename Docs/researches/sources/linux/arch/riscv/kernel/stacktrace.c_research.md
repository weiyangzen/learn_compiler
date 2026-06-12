# Research: sources/linux/arch/riscv/kernel/stacktrace.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/stacktrace.c`. This disables KASAN checking when reading a value from another task's stack, since the other task could be running on another CPU and could have poisoned the stack in the meantime.

## Important APIs/Data Structures
Top-level routines include `fp_is_valid`, `walk_stackframe`, `walk_stackframe`, `print_trace_address`, `dump_backtrace`, `show_stack`, `save_wchan`, `__get_wchan`. Important type declarations include `struct stackframe *frame;`; `struct pt_regs *regs, bool (*fn)(void *, unsigned long), void *arg)`; `struct task_struct *task, struct pt_regs *regs)`; `struct stackframe buftail;`.

## Control Flow
Top-level flow is organized around `fp_is_valid`, `walk_stackframe`, `walk_stackframe`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases. User-context paths validate and stage data before writing back into live task or register state. Trap and exception wrappers preserve entry/exit invariants around the main body.

## Dependencies
Primary headers: `<linux/export.h>`, `<linux/kallsyms.h>`, `<linux/sched.h>`, `<linux/sched/debug.h>`, `<linux/sched/task_stack.h>`, `<linux/stacktrace.h>`, `<linux/ftrace.h>`, `<asm/stacktrace.h>`.

## Integration Points
Within the allowed subset, `dump_backtrace` is referenced by `process.c`.

## Risks
User memory marshaling is a key risk area; layout drift or partial-copy handling bugs can corrupt architectural state or return the wrong fault mode. The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.
