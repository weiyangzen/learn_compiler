# Research: sources/linux/rust/syn/span.rs

## Purpose
This file provides `IntoSpans`, an internal conversion trait that normalizes span inputs for token constructors.

## Important APIs/data structures
- `IntoSpans<S>` has one method, `into_spans`.
- Implementations convert a single `Span` into `Span`, `[Span; 1]`, `[Span; 2]`, `[Span; 3]`, and `DelimSpan`.
- Array implementations pass through existing span arrays.
- `DelimSpan` pass-through is supported.

## Control flow
Conversions are direct value transformations. The `Span -> DelimSpan` conversion creates a none-delimited empty `Group`, sets its span, and reads its delimiter span.

## Dependencies
It depends on `proc_macro2::{Span, Group, Delimiter, TokenStream}` and `proc_macro2::extra::DelimSpan`.

## Integration points
Token constructors in `token.rs` use `IntoSpans` so callers can instantiate keyword, punctuation, and delimiter token structs from either one span or the exact span container the token stores.

## Risks
Using one span for multi-character punctuation duplicates the same span for all characters. `Span -> DelimSpan` is synthetic and may not preserve open/close delimiter distinction.

## Test/build signals
Compile-time type inference is the key signal. Token construction examples in `token.rs` exercise these conversions indirectly.
