# Research: sources/linux/rust/quote/format.rs

## Purpose
This file implements the `format_ident!` macro used to construct `proc_macro2::Ident` values with `format!`-like syntax and quote-specific span inheritance.

## Important APIs/data structures
The public macro is `format_ident!`; the hidden worker macro is `format_ident_impl!`. It relies on `__private::IdentFragmentAdapter`, `__private::format`, `__private::mk_ident`, and optional named `span = ...` handling.

## Control flow
`format_ident!` initializes state with no selected span and the format string, then delegates to `format_ident_impl!`. The implementation macro folds positional and named arguments into a final `format!` call, adapting each argument through `IdentFragmentAdapter` and taking the first available fragment span unless an explicit `span` argument overrides it. The final formatted string is passed to `mk_ident`.

## Dependencies
The macro depends on `IdentFragment`, proc_macro2 `Ident`/`Span` through hidden runtime re-exports, and Rust formatting traits supported by `IdentFragmentAdapter`.

## Integration points
`quote!` users use this macro when interpolation must create a single identifier instead of adjacent tokens. `runtime.rs::mk_ident` handles raw identifier prefixes and actual `Ident` construction.

## Risks
The macro panics if the formatted string is not a valid identifier. Only a limited set of formatting traits is supported for default `{}` formatting. Span selection can be surprising when multiple identifier fragments are present, because the first fragment span wins unless explicitly overridden.

## Test/build signals
The file contains extensive doctests for raw identifiers, span override, and integer formatting. Compile failures here would surface quickly in macros that generate identifiers.
