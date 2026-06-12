# Research: sources/linux/drivers/android/binder/rust_binder_events.c

## Purpose
This file instantiates the Rust Binder tracepoints and defines the string tables used to decode Binder command and return codes in trace output.

## Important APIs/Data Structures
- `binder_command_strings[]`: maps `_IOC_NR(BC_*)` values to command names.
- `binder_return_strings[]`: maps `_IOC_NR(BR_*)` values to return names.
- `#define CREATE_TRACE_POINTS` and `#define CREATE_RUST_TRACE_POINTS` before including `rust_binder_events.h`: causes tracepoint definitions to be emitted.

## Control Flow
There is effectively no dynamic control flow in this file. It provides static data and triggers the preprocessor-based generation of tracepoint code from `rust_binder_events.h`.

## Dependencies
- Includes `rust_binder.h` for opaque Rust Binder type accessors used by the trace header.
- Includes `rust_binder_events.h`, which references the string arrays declared here.

## Integration Points
- Used by Rust-side tracing wrappers in `trace` code through the generated tracepoints.
- `stats.rs` also reuses the command/return string arrays via `extern "C"` imports for debug printing.

## Risks
- The arrays must stay aligned with the highest supported Binder command/reply numbers. Missing or reordered entries would mislabel trace output and stats.
- Because the arrays are used from both C and Rust, changes must preserve symbol names and lengths expected by `stats.rs`.

## Test/Build Signals
- Build signal is successful generation and linkage of the tracepoint object.
- Runtime signal is readable Binder trace output and correct command names in stats dumps.
