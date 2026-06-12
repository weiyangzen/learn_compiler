# Research: sources/linux/rust/quote/ident_fragment.rs

## Purpose
This file defines the specialized formatting trait used by `format_ident!` to format only values that are expected to be valid identifier fragments.

## Important APIs/data structures
`IdentFragment` has `fmt(&self, &mut fmt::Formatter)` and optional `span(&self) -> Option<Span>`. Implementations are provided for references, mutable references, `proc_macro2::Ident`, `Cow`, booleans, strings, chars, and unsigned integer types.

## Control flow
Forwarding implementations delegate to the underlying value. The `Ident` implementation converts the identifier to a string, strips a leading `r#` raw prefix if present, and returns the identifier's span for inheritance.

## Dependencies
The file depends on `alloc::borrow::Cow`, `core::fmt`, and `proc_macro2::{Ident, Span}`.

## Integration points
`format.rs` wraps arguments in `IdentFragmentAdapter`, which calls this trait and queries spans. `runtime.rs` then turns the formatted identifier text into an actual `Ident`.

## Risks
The trait intentionally excludes many `Display` types to avoid accidental non-identifier characters. Implementing it for custom types requires ensuring the formatted output is identifier-safe, or `format_ident!` will panic later.

## Test/build signals
Doctests in `format.rs` exercise the main behavior. Type-checking of `format_ident!` invocations is the primary build signal for supported fragment types.
