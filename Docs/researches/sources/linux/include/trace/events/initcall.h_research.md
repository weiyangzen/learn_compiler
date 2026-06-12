# Research: sources/linux/include/trace/events/initcall.h

## Purpose
`initcall.h` defines initcall tracepoints for boot initcall level transitions, function start, and function finish.

## Important APIs/data structures
- `TRACE_SYSTEM` is `initcall`.
- Trace events: `initcall_level`, `initcall_start`, `initcall_finish`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events capture initcall level strings/functions and return codes.

## Control flow
Kernel init emits level events as it enters each initcall phase, start before invoking an initcall, and finish after return.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; call sites pass initcall function pointers or level identifiers.

## Integration points
Supports boot-time profiling and failure diagnosis for built-in driver/subsystem initialization.

## Risks
Function pointer printing depends on kallsyms/symbol resolution; slow or failing initcalls require correlation with timestamps from tracing.

## Test/build signals
Build validates init tracepoint prototypes; runtime signal is `events/initcall/*` during boot or with initcall tracing enabled.
