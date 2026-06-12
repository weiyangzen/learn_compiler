# Research: sources/linux/arch/sparc/kernel/stacktrace.c

## Purpose
This file implements kernel stack unwinding for SPARC tasks. It walks register-window and trap-frame layouts to collect PCs for diagnostic stack traces, including optional function-graph tracer return redirection handling.

## Important APIs/data structures
- Internal walker: `__save_stack_trace(struct thread_info *tp, struct stack_trace *trace, bool skip_sched)`.
- Public APIs: `save_stack_trace()`, `save_stack_trace_tsk()`, both exported with `EXPORT_SYMBOL_GPL`.
- Key stack structures: `struct sparc_stackf`, `struct pt_regs`, `struct thread_info`, `struct stack_trace`.
- Helpers from `kstack.h`: `kstack_valid()`, `kstack_is_trap_frame()`.
- Optional tracing integration: `return_to_handler`, `ftrace_graph_get_ret_stack()`.

## Control flow
- For the current task, the code flushes any pending stack-trace state and reads `%fp`; for other tasks it starts from `thread_info->ksp`.
- It converts the saved stack pointer into a biased frame pointer, then repeatedly:
  - validates the frame,
  - distinguishes trap frames from regular stack frames,
  - extracts the next PC and next frame pointer,
  - applies `trace->skip`,
  - optionally filters scheduler frames,
  - stores the PC into the trace buffer until `max_entries` is reached.
- With function-graph tracing enabled, it detects `return_to_handler` frames and substitutes the original return address from the ftrace return stack.

## Dependencies
- Generic stacktrace and scheduler-debug infrastructure.
- SPARC register-window and trap-frame layout knowledge from `<asm/stacktrace.h>` and `kstack.h`.
- Optional function graph tracer support.

## Integration points
- Used by generic stack-trace consumers such as debug dumps, lockdep, warnings, and profiling features.
- Task-specific unwinding allows diagnostics on blocked or non-current tasks, subject to valid saved `ksp` state.
- The GPL exports make this logic available to other in-kernel SPARC-aware debug subsystems.

## Risks
- Stack walking depends on precise frame layout and valid trap-frame detection; corruption or stale saved stack pointers terminate the walk early.
- Remote-task traces can be incomplete if the target task’s saved `ksp` is transient or inconsistent.
- Function-graph tracer integration assumes the ret-stack bookkeeping matches the observed artificial return frame pattern.

## Test/build signals
- Build signals include conditional code under `CONFIG_FUNCTION_GRAPH_TRACER`.
- Runtime validation is indirect: panic traces, `dump_stack()`-like users, and task stacktrace consumers should produce coherent call chains.
- Exported symbols indicate intended reuse and linkage by broader debug code.
