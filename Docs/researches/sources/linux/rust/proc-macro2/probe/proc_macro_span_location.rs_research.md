# Research: sources/linux/rust/proc-macro2/probe/proc_macro_span_location.rs

## Purpose
This probe isolates the subset of `proc_macro::Span` start/end and line/column APIs stabilized in Rust 1.88.

## Important APIs/data structures
It exports `start`, `end`, `line`, and `column`, all operating on `proc_macro::Span`.

## Control flow
The functions directly invoke the corresponding compiler span methods. There is no local state or branching.

## Dependencies
The only dependency is `proc_macro::Span`.

## Integration points
`wrapper.rs` uses this module under `all(span_locations, proc_macro_span_location)` to calculate public `LineColumn` values for compiler spans. It calls `start`/`end` and then reads line and column from the returned spans.

## Risks
Compiler columns are adjusted in `wrapper.rs` with `saturating_sub(1)`, so downstream behavior depends on the compiler's indexing convention. If this probe cfg is not enabled, procedural macro spans report zero locations.

## Test/build signals
The file is a compile probe; successful compilation enables the cfg path. There are no local unit tests.
