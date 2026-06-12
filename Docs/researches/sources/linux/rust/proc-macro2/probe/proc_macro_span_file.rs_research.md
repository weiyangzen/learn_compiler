# Research: sources/linux/rust/proc-macro2/probe/proc_macro_span_file.rs

## Purpose
This probe isolates the subset of `proc_macro::Span` file path APIs stabilized in Rust 1.88.

## Important APIs/data structures
It exposes `file(&Span) -> String` and `local_file(&Span) -> Option<PathBuf>`.

## Control flow
Both functions are direct forwarding wrappers with no conditional runtime behavior.

## Dependencies
The file depends on `proc_macro::Span` and `std::path::PathBuf`.

## Integration points
`wrapper.rs` uses this module under `all(span_locations, proc_macro_span_file)` to implement public `Span::file` and `Span::local_file` in compiler-backed mode. Without the cfg, wrapper mode falls back to placeholder display paths or `None`.

## Risks
Path remapping and artificial macro paths still affect returned strings; callers should not treat `file()` as a filesystem path. The cfg must match actual compiler support.

## Test/build signals
Compilation of this small probe is the support check. No runtime tests are defined here.
