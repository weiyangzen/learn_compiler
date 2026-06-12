# Research: sources/linux/arch/microblaze/kernel/stacktrace.c

## Purpose
Exposes MicroBlaze stack backtrace capture to generic kernel users.

## Important APIs/Data Structures
Provides `save_stack_trace(struct stack_trace *trace)` and `save_stack_trace_tsk(struct task_struct *tsk, struct stack_trace *trace)`, both backed by `microblaze_unwind()`.

## Control Flow
The current-task path bumps `trace->skip` by two to hide the helper frames, then invokes the MicroBlaze unwinder with a null task argument so it samples the current PC/SP. The task-specific path simply asks the unwinder to start from the target task’s saved state.

## Dependencies
Depends on `asm/unwind.h` and generic stacktrace structures.

## Integration Points
This is the thin adapter used by generic stacktrace consumers, crash diagnostics, and tracing/debug subsystems.

## Risks
Correctness depends entirely on the unwinder’s instruction-pattern heuristics in `unwind.c`; this file adds no validation of its own.

## Test/Build Signals
Build signal is `EXPORT_SYMBOL_GPL()` for both helpers. Runtime signal is whether generic stack traces on MicroBlaze return usable frame lists.
