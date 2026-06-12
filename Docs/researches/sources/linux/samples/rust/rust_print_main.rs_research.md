# Research: sources/linux/samples/rust/rust_print_main.rs

## Purpose
Demonstrate Rust kernel printing macros, formatting, `Arc` printing, and calling a trace event.

## Important APIs/Data Structures
Uses `pr_emerg!` through `pr_info!`, `pr_cont!`, `Arc`, `UniqueArc`, dynamic display dispatch, and `kernel::declare_trace!` for `rust_sample_loaded`.

## Control Flow
Module init logs messages at several priorities with and without arguments, demonstrates continuation printing, runs `arc_print`, and emits `trace_rust_sample_loaded(42)`. Drop logs exit.

## Dependencies
Requires Rust kernel support and the C tracepoint definitions from `rust_print_events.c`.

## Integration Points
Connects Rust logging macros, allocation-backed reference counting, debug formatting, and generated trace events.

## Risks
Trace call safety is declared as always safe; correctness depends on the matching tracepoint being generated and linked.

## Test/Build Signals
Builds as part of `rust_print`; load logs at all severity levels and trace event emission validate behavior.
