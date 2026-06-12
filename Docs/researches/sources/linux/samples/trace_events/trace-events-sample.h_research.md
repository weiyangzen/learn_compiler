# Research: sources/linux/samples/trace_events/trace-events-sample.h

## Purpose
Define a broad set of sample trace events and document trace event macro features.

## Important APIs/Data Structures
Defines `TRACE_SYSTEM sample-trace`, `TRACE_SYSTEM_VAR sample_trace`, helper `__length_of`, enum values exported with `TRACE_DEFINE_ENUM`, `TRACE_EVENT`, `TRACE_EVENT_CONDITION`, `TRACE_EVENT_FN`, `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, `DEFINE_EVENT_CONDITION`, `DEFINE_EVENT_FN`, `DEFINE_EVENT_PRINT`, and relative-location fields.

## Control Flow
When included normally, it declares tracepoint call sites and metadata. When included with `CREATE_TRACE_POINTS`, `define_trace.h` generates tracepoint definitions. Runtime assignment blocks copy arrays, strings, vstrings, bitmasks, cpumasks, and relative-location data into ring-buffer entries.

## Dependencies
Depends on `<linux/tracepoint.h>` and local include-path setup from the Makefile.

## Integration Points
Used by `trace-events-sample.c` to define and call sample tracepoints visible through ftrace/perf trace event infrastructure.

## Risks
Trace headers are intentionally multi-included; helper functions must be separately guarded. Format strings become user-visible ABI-like files under tracing.

## Test/Build Signals
Successful module build and event format files under `events/sample-trace/*` validate definitions.
