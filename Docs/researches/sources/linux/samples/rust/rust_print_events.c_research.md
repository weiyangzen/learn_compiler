# Research: sources/linux/samples/rust/rust_print_events.c

## Purpose
Instantiate tracepoints used by the Rust printing sample.

## Important APIs/Data Structures
Defines `CREATE_TRACE_POINTS` and `CREATE_RUST_TRACE_POINTS` before including `<trace/events/rust_sample.h>`.

## Control Flow
There is no runtime function here; compilation of this translation unit generates tracepoint definitions.

## Dependencies
Depends on the Rust sample trace event header and C tracepoint infrastructure.

## Integration Points
Linked into the `rust_print` module through `rust_print-y`.

## Risks
Only one translation unit should create these tracepoints; duplicate defines elsewhere would conflict.

## Test/Build Signals
Build success of `rust_print_events.o` and available `rust_sample` tracepoint symbols are the signals.
