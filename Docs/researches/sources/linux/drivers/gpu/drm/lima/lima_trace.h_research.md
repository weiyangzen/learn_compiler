# Research: sources/linux/drivers/gpu/drm/lima/lima_trace.h

## Purpose
Declares Lima trace events used to observe GPU task submission and execution without adding direct logging to hot paths.

## Important APIs/Data Structures
Defines `TRACE_SYSTEM lima`, event class `lima_task`, and concrete events `lima_task_submit` and `lima_task_run`. Captured fields are scheduler fence context, seqno, and scheduler pipe name.

## Control Flow
Trace event flow is macro based. `TP_fast_assign` reads `task->base.s_fence->finished` and `task->base.sched->name`; `TP_printk` formats the trace payload. The final include of `trace/define_trace.h` outside the include guard follows kernel tracepoint rules.

## Dependencies
Depends on `<linux/tracepoint.h>` and the DRM scheduler job/fence fields embedded in `struct lima_sched_task`.

## Integration Points
Used by `lima_sched.c` at task queue and run points, and instantiated by `lima_trace.c`. The `TRACE_INCLUDE_PATH` value connects generated trace code to the driver source location.

## Risks
Tracepoints assume the job has a scheduler fence and scheduler pointer when emitted. Moving or renaming the file path can require updating `TRACE_INCLUDE_PATH`.

## Test/Build Signals
Compile-time signal is successful trace header generation. Runtime signal is trace output showing context, seqno, and pipe values for submitted and running Lima tasks.
