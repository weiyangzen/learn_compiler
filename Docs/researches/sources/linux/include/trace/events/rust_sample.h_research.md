# Research: sources/linux/include/trace/events/rust_sample.h

## Purpose
Defines a minimal `rust_sample` trace system used by Rust sample code to demonstrate C tracepoint integration.

## Important APIs/Data Structures
`TRACE_EVENT(rust_sample_loaded)` records a single integer value supplied by the sample.

## Control Flow
The Rust sample emits the tracepoint when loaded or initialized; the event copies the integer into trace storage and prints it.

## Dependencies
Includes `linux/tracepoint.h` and depends on the Rust sample call site providing the value.

## Integration Points
Serves as a small trace ABI for validating that Rust kernel sample code can emit standard Linux trace events.

## Risks
The event is intentionally simple; its main risk is drifting from sample code expectations or being used as a template without adding domain-specific fields.

## Test/Build Signals
Build validates trace generation for the Rust sample configuration. Runtime signal is a `rust_sample:rust_sample_loaded` event when the sample is loaded.
