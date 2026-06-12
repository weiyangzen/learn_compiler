# Research: sources/linux/rust/syn/spanned.rs

## Purpose
This file exposes Syn's `Spanned` trait for obtaining a span covering a syntax tree node's token contents.

## Important APIs/data structures
- `Spanned` is sealed by a private trait.
- `Spanned::span(&self) -> Span` returns the node's combined span or `Span::call_site()` for empty output.
- A blanket impl covers all `T: quote::spanned::Spanned`.
- Private sealing also includes `QSelf` under `full` or `derive`.

## Control flow
`span` delegates to `quote::spanned::Spanned::__span()`, which computes the span from token output. The module documentation notes that full span joining depends on compiler support and may fall back to the first token.

## Dependencies
It depends on `proc_macro2::Span` and `quote::spanned::Spanned`.

## Integration points
Procedural macros use this trait with `quote_spanned!` and diagnostics. Many Syn AST nodes implement `ToTokens`, so they receive `Spanned` automatically.

## Risks
Span joining is limited outside nightly compiler support. For diagnostics spanning complex nodes, `Error::new_spanned` may be more precise than relying on this trait alone.

## Test/build signals
Documentation examples show diagnostic span use. Build coverage depends on the quote crate's `Spanned` implementation and feature-gated sealing for `QSelf`.
