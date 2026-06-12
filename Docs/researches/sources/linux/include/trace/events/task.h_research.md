# Research: sources/linux/include/trace/events/task.h

## Purpose
This header defines task metadata tracepoints for task creation, task rename, and unknown `prctl()` options. It provides lightweight process-observability events outside the heavier scheduler trace catalog.

## Important APIs/data structures
Generated APIs include `trace_task_newtask()`, `trace_task_rename()`, and `trace_task_prctl_unknown()`. `task_newtask` records PID, comm, clone flags, and `oom_score_adj`. `task_rename` records PID, old comm, new comm, and `oom_score_adj`. `task_prctl_unknown` records the unknown option and arguments 2 through 5.

The events depend on `struct task_struct`, `TASK_COMM_LEN`, `task->signal->oom_score_adj`, clone flags, and prctl argument values.

## Control flow
Process creation code emits `task_newtask` after a new task exists and clone flags are known. Rename paths emit `task_rename` when a comm change is requested, copying the current comm and requested new comm. The prctl path emits `task_prctl_unknown` when an option is not recognized.

## Dependencies
The header includes `<linux/tracepoint.h>` and relies on task structures being visible at call sites. It uses `memcpy()` for fixed comm arrays and `strscpy()` for the new comm string.

## Integration points
The tracepoints integrate with process lifecycle monitoring, OOM tuning diagnostics, container/process tracing, ftrace/perf/BPF, and debugging of unexpected `prctl()` use.

## Risks
Task comm values are fixed-size and can be truncated. `task->signal` must be valid when reading `oom_score_adj`. Unknown prctl argument values may be pointers or sensitive process-provided data. The source uses `entry->oldcomm`/`entry->newcomm` in `TP_fast_assign`; this relies on trace macro context where `entry` is available.

## Test/build signals
Build signals include generated `task:*` event metadata and successful trace macro expansion. Runtime signals include `task_newtask` on fork/clone, `task_rename` on comm changes, and `task_prctl_unknown` when unsupported prctl options are exercised.
