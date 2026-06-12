# Research: sources/linux/drivers/gpu/drm/lima/lima_trace.c

## Purpose
Instantiates Lima tracepoints by defining `CREATE_TRACE_POINTS` and including the trace header after bringing in scheduler task definitions.

## Important APIs/Data Structures
No public functions are defined. The important API effect is generation of tracepoint symbols declared in `lima_trace.h` for `lima_task_submit` and `lima_task_run`.

## Control Flow
The file's control flow is preprocessor driven: include `lima_sched.h`, define tracepoint creation, then include `lima_trace.h` so the kernel trace framework emits storage and registration data.

## Dependencies
Depends on the Linux tracepoint generation convention and on `struct lima_sched_task` being visible before the trace event field expressions are compiled.

## Integration Points
Integrated by build linkage: there should be exactly one C file defining `CREATE_TRACE_POINTS` for the Lima trace header. `lima_sched.c` calls the trace events during task lifecycle.

## Risks
Multiple translation units defining `CREATE_TRACE_POINTS` for the same header would cause duplicate symbols. If scheduler fields change, trace assignment in the header can break this file's compile.

## Test/Build Signals
Build success confirms tracepoint instantiation. Runtime signals are events visible under ftrace/perf for Lima task submit and run.
