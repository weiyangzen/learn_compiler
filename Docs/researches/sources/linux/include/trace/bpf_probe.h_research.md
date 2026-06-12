# Research: sources/linux/include/trace/bpf_probe.h

## Purpose
Provides tracepoint macro redefinitions that generate BPF raw tracepoint probe declarations and BTF type metadata for event classes and concrete events.

## Important APIs/Data Structures
- Structures: `bpf_raw_event_map`.
- Functions/helpers: `void`.
- Key macros/constants include `__perf_count`, `__perf_task`, `UINTTYPE`, `__CAST_TO_U64`, `__CAST1`, `__CAST2`, `__CAST3`, `__CAST4`, `__CAST5`, `__CAST6`, `__CAST7`, `__CAST8`, `__CAST9`, `__CAST10`, and 15 more.

## Control Flow
Trace event headers are included after these macros are defined. `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, and `DECLARE_TRACE` expand into BPF callback prototypes, argument casting to u64 arrays, and `bpf_raw_event_map` records placed in the `__bpf_raw_tp_map` section.

## Dependencies
Direct includes: `"stages/stage6_event_callback.h"`, `<linux/args.h>`.

## Integration Points
Part of the trace-event generation pipeline and depends on staged trace macros plus `TRACE_INCLUDE_FILE` re-inclusion of the active event header.

## Risks
Trace macro changes can affect every trace header that includes the wrapper; include-order and section-placement mistakes usually show up as compile failures or missing tracepoints.

## Test/Build Signals
Build coverage is trace event generation with a header that re-includes `TRACE_INCLUDE_FILE`. Runtime/build signals include generated tracepoint symbols, BTF/raw tracepoint metadata, and successful BPF attachment where applicable.
