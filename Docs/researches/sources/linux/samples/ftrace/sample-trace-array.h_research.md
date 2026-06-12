# Research: sources/linux/samples/ftrace/sample-trace-array.h

## Purpose

Tracepoint definition header for the ftrace trace-array sample, declaring the `sample_event` trace event under a non-C-identifier display system name.

## Important APIs and Data Structures

Defines `TRACE_SYSTEM sample-subsystem`, `TRACE_SYSTEM_VAR sample_subsystem`, `TRACE_EVENT(sample_event, TP_PROTO(int count, unsigned long time), ...)`, `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and includes `trace/define_trace.h`.

## Control Flow

When included normally it declares the tracepoint; when included from `sample-trace-array.c` with `CREATE_TRACE_POINTS`, it generates the tracepoint implementation and event format metadata.

## Dependencies

Depends on Linux tracepoint macros, the multi-read header pattern required by trace events, and a source file that defines `CREATE_TRACE_POINTS` exactly once.

## Integration Points

Consumed by `sample-trace-array.c`, where `trace_sample_event(count, jiffies)` records count/time fields into the sample trace array event stream.

## Risks

Trace headers intentionally avoid conventional include-guard-only behavior; changing `TRACE_INCLUDE_FILE` or path can break generated trace code; `TRACE_SYSTEM_VAR` is needed because the visible system name contains a hyphen.

## Test and Build Signals

Build signal is generated trace event code compiling. Runtime signal is event format availability under the sample subsystem and correct `count value=... at jiffies=...` formatting.
