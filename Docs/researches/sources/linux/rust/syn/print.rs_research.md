# Research: sources/linux/rust/syn/print.rs

## Purpose
This small utility file provides a wrapper used during token printing when an optional token should print either its stored value or a default token.

## Important APIs/data structures
- `TokensOrDefault<'a, T>(pub &'a Option<T>)` wraps an optional token-like value.
- Its `ToTokens` impl requires `T: ToTokens + Default`.

## Control flow
`to_tokens` matches the referenced `Option<T>`. If `Some`, it prints the stored value. If `None`, it constructs `T::default()` and prints that instead.

## Dependencies
It depends on `proc_macro2::TokenStream` and `quote::ToTokens`.

## Integration points
Path printing imports `TokensOrDefault`; it is useful for synthetic punctuation during printing where the AST stores optional syntax but output requires a token in some styles.

## Risks
Default token spans are call-site spans, so fallback printing may lose original source span information. It should only be used when syntactic output matters more than preserving an explicit stored token.

## Test/build signals
No direct tests in this file. Build coverage comes through modules that use it under the printing feature.
