# Research: sources/linux/arch/openrisc/kernel/stacktrace.c

## Purpose
Stacktrace glue that feeds the OpenRISC unwinder into the generic Linux stack trace collection APIs.

## Important APIs/Data Structures
- functions: `save_stack_address`, `save_stack_trace`, `save_stack_address_nosched`, `save_stack_trace_tsk`, `save_stack_trace_regs`
- declarations: `EXPORT_SYMBOL_GPL`
- data structures/types: `struct stack_trace`, `struct task_struct`, `struct pt_regs`

## Control Flow
The stacktrace helpers repeatedly call the architecture unwinder, filter or record returned PCs, and stop once the trace buffer is full or unwinding can no longer progress.

## Dependencies
- Direct includes: `linux/export.h`, `linux/sched.h`, `linux/sched/debug.h`, `linux/sched/task_stack.h`, `linux/stacktrace.h`, `asm/processor.h`, `asm/unwinder.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `save_stack_address`, `save_stack_trace`, `save_stack_address_nosched`, `save_stack_trace_tsk`, `save_stack_trace_regs`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
