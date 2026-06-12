# Research: sources/linux/rust/quote/ext.rs

## Purpose
This file defines `TokenStreamExt`, a sealed extension trait used by `ToTokens` implementations to append tokens and repeated token sequences to a `proc_macro2::TokenStream`.

## Important APIs/data structures
`TokenStreamExt` exposes `append`, `append_all`, `append_separated`, and `append_terminated`. The trait is sealed by a private `Sealed` trait implemented only for `proc_macro2::TokenStream`.

## Control flow
`append` extends the stream with one converted `TokenTree`. `append_all` calls `ToTokens::to_tokens` for every input item. `append_separated` enumerates items and emits the separator before every element after the first. `append_terminated` emits the terminator after every element, including the last.

## Dependencies
The file depends on quote's `ToTokens`, `core::iter`, and `proc_macro2::{TokenStream, TokenTree}`.

## Integration points
Custom `ToTokens` implementations in syn or user code use this trait to build streams. Quote runtime helpers also use append-style behavior for generated punctuation, identifiers, groups, and literals.

## Risks
The trait is intentionally not extensible outside the crate; downstream code cannot implement it for custom streams. Separator and terminator behavior is precise and easy to misuse if callers expect no trailing separator.

## Test/build signals
The doc example checks `append_all` interpolation behavior. Broader signals come from quote macro expansions and syn printing implementations compiling against the extension methods.
