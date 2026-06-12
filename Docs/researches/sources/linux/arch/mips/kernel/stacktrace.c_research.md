# Research: sources/linux/arch/mips/kernel/stacktrace.c

## Purpose
- Implements MIPS stack-trace collection for the generic stacktrace subsystem.
- Supports both current-task and remote-task stack capture.

## Important APIs/Data Structures
- `save_raw_context_stack()` scans raw stack words and records kernel text addresses.
- `save_context_stack()` prefers structured unwinding via `unwind_stack()` when kallsyms and valid PC state are available.
- `save_stack_trace()` and `save_stack_trace_tsk()` are the exported entry points.

## Control Flow
- `save_stack_trace()` delegates to `save_stack_trace_tsk(current, ...)`.
- `save_stack_trace_tsk()` seeds synthetic register state for the target task, using saved thread registers for remote tasks or `prepare_frametrace()` for the current task.
- `save_context_stack()` either performs symbolic unwind or falls back to raw stack scanning until the buffer fills.

## Dependencies
- Depends on `struct stack_trace`, task stack helpers, kallsyms-aware unwind helpers, and scheduler debug helpers.

## Integration Points
- Exports `save_stack_trace()` and `save_stack_trace_tsk()` for generic stack dumping, diagnostics, and profiling consumers.
- Shares `raw_show_trace` behavior with the trap/debug code paths.

## Risks
- Remote-task traces rely on saved thread register snapshots and can be incomplete or misleading if the task state is stale.
- Raw scanning is heuristic and may collect false positives when structured unwind is unavailable.

## Test/Build Signals
- `EXPORT_SYMBOL_GPL` on both public entry points is the primary build signal.
- Runtime validation is successful collection of non-empty traces for current and sleeping tasks.
