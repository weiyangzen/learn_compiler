# Research: sources/linux/include/trace/events/gpu_mem.h

## Purpose
`gpu_mem.h` defines a generic GPU memory accounting tracepoint for total memory attributed to a GPU and process.

## Important APIs/data structures
- `TRACE_SYSTEM` is `gpu_mem`.
- Trace events: `gpu_mem_total`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- `gpu_mem_total` records GPU id, process id, and total size in bytes.

## Control flow
GPU drivers emit the event when their accounting total changes so user-space tools can track per-process GPU memory over time.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; driver call sites provide the GPU identifier, PID, and size.

## Integration points
Consumed by Android/Linux tracing and GPU driver accounting paths for memory attribution.

## Risks
Accounting semantics are driver-defined; PID reuse and shared allocations can complicate interpretation.

## Test/build signals
Compile signal is tracepoint prototype agreement; runtime signal is `events/gpu_mem/gpu_mem_total` showing updates during GPU allocation/free paths.
