# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_trace_event.h

## Purpose
Defines AtomISP tracepoints for memory accounting, debug messages, C-state transitions, and P-state/frequency utilization events.

## Important APIs/Data Structures
Trace events are `camera_meminfo`, `camera_debug`, `ipu_cstate`, and `ipu_pstate`. Each uses Linux tracepoint macros with fixed-size string fields and integer payloads.

## Control Flow
Tracepoint definitions expand into generated tracing infrastructure when included with `CREATE_TRACE_POINTS` by a C file. Runtime flow is event emission by `trace_*()` calls, for example `trace_ipu_cstate()` in power transitions.

## Dependencies
Depends on `<linux/tracepoint.h>`, `<linux/string.h>`, and the kernel trace generation include `<trace/define_trace.h>`.

## Integration Points
`atomisp_v4l2.c` includes this header and emits power-state traces. Other AtomISP memory/debug paths can emit the memory and debug events.

## Risks
`TRACE_INCLUDE_PATH` is `.` and `TRACE_INCLUDE_FILE` is `atomisp_trace_event`, so build layout matters. String payloads are truncated to 24 bytes by `strscpy()`.

## Test/Build Signals
Build success confirms trace macro generation. Runtime validation is tracefs/perf showing `atomisp:*` events during probe, power transitions, and memory activity.
