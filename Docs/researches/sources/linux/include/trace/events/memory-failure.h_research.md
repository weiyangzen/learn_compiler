# Research: sources/linux/include/trace/events/memory-failure.h

## Purpose
`memory-failure.h` defines memory failure tracepoint reporting hardware-poison handling outcomes.

## Important APIs/data structures
- `TRACE_SYSTEM` is `memory_failure`.
- Trace events: `memory_failure_event`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- `memory_failure_event` records PFN, page type, and result, with symbolic type/result tables.

## Control flow
Memory failure handling emits the event after classifying a poisoned page and determining the recovery result.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `linux/mm.h`, `trace/define_trace.h`
- Includes `linux/mm.h` and `linux/tracepoint.h`; result/type enums are maintained in the header for trace decoding.

## Integration points
Feeds RAS diagnostics for hwpoison, soft-offline, and recovery behavior.

## Risks
PFN-level data is low-level and may be restricted; type/result enums must match memory-failure core logic.

## Test/build signals
Build signal is memory-failure tracepoint compatibility; runtime signal is `events/memory_failure/memory_failure_event` during hwpoison injection or real errors.
