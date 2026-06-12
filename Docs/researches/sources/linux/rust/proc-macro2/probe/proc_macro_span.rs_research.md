# Research: sources/linux/rust/proc-macro2/probe/proc_macro_span.rs

## Purpose
This probe exercises the broad unstable `proc_macro::Span` and `Literal::subspan` API surface expected by `proc-macro2`.

## Important APIs/data structures
The file exports thin functions for `byte_range`, `start`, `end`, `line`, `column`, `file`, `local_file`, `join`, and `subspan`. It imports `proc_macro::{Literal, Span}`, `core::ops::{Range, RangeBounds}`, and `std::path::PathBuf`.

## Control flow
Each function forwards directly to the same-named compiler API on `Span` or `Literal`. There is no branching except cfg attributes enabling `feature(proc_macro_span)` when running as a build probe.

## Dependencies
It depends on the compiler `proc_macro` crate and unstable feature availability. The `RUSTC_BOOTSTRAP` option is included in a const under `procmacro2_build_probe` so cache keys notice bootstrap state.

## Integration points
When this probe compiles, `wrapper.rs` can call the module for span byte ranges, line/column-derived locations, file paths, joins, and literal subspans in procedural macro mode.

## Risks
These APIs are unstable or historically unstable; compiler signature changes can break the probe or change behavior. Calling through this module is only valid inside procedural macro contexts.

## Test/build signals
Successful compilation is the intended test. Failure should prevent `proc_macro_span` cfg from being enabled, and `lib.rs` has a nightly testing compile error if probing unexpectedly fails.
