# Research: sources/linux/include/trace/define_custom_trace.h

## Purpose
Implements the custom-trace include wrapper that turns custom trace event definitions into custom tracepoint objects while managing recursive include state.

## Important APIs/Data Structures
- Key macros/constants include `TRACE_CUSTOM_EVENT`, `DEFINE_CUSTOM_EVENT`, `TRACE_INCLUDE_FILE`, `UNDEF_TRACE_INCLUDE_FILE`, `__TRACE_INCLUDE`, `UNDEF_TRACE_INCLUDE_PATH`, `TRACE_INCLUDE`, `TRACE_CUSTOM_MULTI_READ`, `CREATE_CUSTOM_TRACE_POINTS`.

## Control Flow
The first pass defines empty custom-event macros and includes the target trace file; the second pass enables `TRACE_CUSTOM_MULTI_READ`, includes `trace_custom_events.h`, then re-includes the original trace file so `TRACE_CUSTOM_EVENT` declarations become generated tracepoints.

## Dependencies
Direct includes: `<linux/stringify.h>`, `<trace/trace_custom_events.h>`.

## Integration Points
Used by trace headers that set `TRACE_INCLUDE_FILE`; it depends on Linux trace include conventions and creates custom trace points when `CREATE_CUSTOM_TRACE_POINTS` is defined.

## Risks
Trace macro changes can affect every trace header that includes the wrapper; include-order and section-placement mistakes usually show up as compile failures or missing tracepoints.

## Test/Build Signals
Build coverage is trace event generation with a header that re-includes `TRACE_INCLUDE_FILE`. Runtime/build signals include generated tracepoint symbols, BTF/raw tracepoint metadata, and successful BPF attachment where applicable.
