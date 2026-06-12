# Research: sources/linux/rust/syn/custom_keyword.rs

## Purpose
This file defines the `custom_keyword!` macro and supporting hidden macros that generate syn token types for identifiers treated as domain-specific keywords.

## Important APIs/data structures
`custom_keyword!($ident)` generates a public struct named `$ident` containing `span: Span`, a constructor function of the same name accepting `IntoSpans`, and feature-gated implementations for parsing, printing, cloning, and extra traits. Hidden helper macros are `impl_parse_for_custom_keyword`, `impl_to_tokens_for_custom_keyword`, `impl_clone_for_custom_keyword`, and `impl_extra_traits_for_custom_keyword`.

## Control flow
With parsing enabled, the generated `CustomToken::peek` checks whether the cursor's current ident text matches the keyword. The `Parse` impl steps the parse stream, consumes the ident on match, and returns an error with an expected-keyword message otherwise. With printing enabled, `ToTokens` creates a proc_macro2 `Ident` using the stored span and appends it.

## Dependencies
The macro expands through syn's `__private` re-exports for `Span`, `IntoSpans`, `Default`, `CustomToken`, `Parse`, `ToTokens`, `TokenStream2`, formatting traits, hashing traits, and stringification helpers.

## Integration points
Macro authors use this when their syntax needs reserved words that Rust does not reserve globally, such as `bool` or `str` in custom DSLs. It plugs into syn lookahead, parse streams, and quote printing like built-in token types.

## Risks
Generated type and constructor names intentionally violate Rust naming conventions and are allowed locally. The parser matches identifier text exactly, so raw identifiers or path contexts need separate handling if desired. Feature-gated impls mean generated tokens have different capabilities depending on enabled syn features.

## Test/build signals
Documentation examples exercise peeking, parsing, printing, construction from span, and trait-gated behavior. Build failures usually indicate missing feature gates or private re-export changes.
