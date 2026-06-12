# Research: sources/linux/rust/quote/spanned.rs

## Purpose
This hidden module supports span extraction for quote and syn by defining a sealed `Spanned` trait.

## Important APIs/data structures
`Spanned` exposes `__span(&self) -> Span`. Implementations cover `Span`, `proc_macro2::extra::DelimSpan`, and all `T: ToTokens`. The helper `join_spans(TokenStream) -> Span` computes a best-effort span over a token stream.

## Control flow
For `Span`, the result is the span itself. For `DelimSpan`, the result is `join()`. For arbitrary `ToTokens`, the value is converted into a `TokenStream`; the first and last token spans are joined if possible, otherwise the first span is used, with `Span::call_site()` for empty streams.

## Dependencies
The file depends on `quote::ToTokens`, `proc_macro2::extra::DelimSpan`, and `proc_macro2::{Span, TokenStream}`.

## Integration points
The trait is not public API except through syn's spanned support. It lets callers use tokenizable syntax nodes as span providers in quote-related diagnostics and generated code.

## Risks
Joining first and last spans is a heuristic and can fail for tokens from different files or non-joinable expansion contexts. Converting arbitrary values to token streams can allocate and may lose more precise internal span information.

## Test/build signals
There are no local tests. Downstream syn span APIs and quote-spanned usage are the practical validation paths.
