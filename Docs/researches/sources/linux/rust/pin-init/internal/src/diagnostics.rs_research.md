# Research: sources/linux/rust/pin-init/internal/src/diagnostics.rs

## Purpose
This file provides a small diagnostic accumulator for the `pin-init-internal` proc macro crate. It lets macro code emit multiple compile errors before returning a final token stream.

## Important APIs/Data Structures
`DiagCtxt(TokenStream)` stores accumulated `compile_error!` tokens. `ErrorGuaranteed(())` is a marker used as the error type after at least one diagnostic has been emitted.

## Control Flow
`DiagCtxt::error` takes a spanned value and message, creates `syn::Error`, converts it to compile-error tokens, extends the accumulator, and returns `ErrorGuaranteed`. `DiagCtxt::with` creates a context, runs a macro expansion closure, appends accumulated errors to successful output, or returns only accumulated diagnostics if expansion failed.

## Dependencies
It depends on `std::fmt::Display`, `proc_macro2::TokenStream`, and `syn::{Error, Spanned}`.

## Integration Points
`internal/src/lib.rs` wraps all exported proc macros in `DiagCtxt::with`. Modules such as `init`, `pin_data`, `pinned_drop`, and `zeroable` use it to report structural misuse while continuing enough analysis to catch related errors.

## Risks
If a macro returns `Err(ErrorGuaranteed)` without first calling `error`, the result would be an empty token stream. Callers must treat `ErrorGuaranteed` as proof that a diagnostic was emitted. Spans are only as good as the syntax nodes supplied.

## Test/Build Signals
Compile-fail tests for bad macro input should show useful errors at relevant spans. Multiple misuse cases in one input should produce more than one diagnostic when the macro continues after `error`.
