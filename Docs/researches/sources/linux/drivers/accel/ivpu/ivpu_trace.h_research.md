# Research: sources/linux/drivers/accel/ivpu/ivpu_trace.h

## Purpose
`ivpu_trace.h` defines the IVPU tracepoint schema for PM, job, and JSM events.

## Important APIs/data structures
- `TRACE_SYSTEM vpu` names the trace namespace.
- `TRACE_EVENT(pm, ...)` records string-labeled power-management milestones.
- `TRACE_EVENT(job, ...)` records job event label plus context ID, engine ID, and job ID taken from `struct ivpu_job`.
- `TRACE_EVENT(jsm, ...)` records JSM event label plus stringified message type, IPC status, request ID, and result from `struct vpu_jsm_msg`.
- Includes `trace/define_trace.h` using the standard kernel tracepoint multi-read pattern.

## Control flow
- The header provides tracepoint definitions only; runtime flow occurs wherever callers invoke `trace_pm()`, `trace_job()`, or `trace_jsm()`.
- Event payload extraction is inline in `TP_fast_assign`, so field choices here determine what becomes visible to tracing tools.

## Dependencies
- Kernel tracepoint infrastructure.
- IVPU internal types from `ivpu_drv.h`, `ivpu_job.h`, `ivpu_jsm_msg.h`, and `ivpu_ipc.h`.
- JSM message string conversion via `ivpu_jsm_msg_type_to_str()`.

## Integration points
- `ivpu_pm.c` uses `trace_pm()` around suspend/resume flows.
- `ivpu_job.c` uses `trace_job()` for create/submit/done transitions.
- IPC/JSM paths can use `trace_jsm()` to correlate firmware commands and replies.

## Risks
- Trace event field extraction dereferences nested pointers such as `job->file_priv`; callers must not trace partially initialized objects.
- The JSM event stores a pointer-to-string result from `ivpu_jsm_msg_type_to_str()`, so trace readability depends on that mapping staying complete.
- Trace schema changes are user-visible to tooling and scripts consuming trace events.

## Test/build signals
- Build signal: `CREATE_TRACE_POINTS` compilation in the companion `.c` file must match these definitions exactly.
- Runtime validation is available through ftrace/tracefs by observing PM, job, and JSM events during workload and suspend/resume activity.
