# Research: sources/linux/rust/syn/tt.rs

## Purpose
This file provides equality and hashing helpers for `proc_macro2::TokenTree` and `TokenStream`, enabling structural comparisons independent of direct proc-macro token identity.

## Important APIs/data structures
- `TokenTreeHelper<'a>(&'a TokenTree)` implements `PartialEq` and `Hash`.
- `TokenStreamHelper<'a>(&'a TokenStream)` implements `PartialEq` and `Hash`.

## Control flow
Token tree equality recurses into groups after checking delimiter kind, compares punctuation character plus spacing, compares literals by `to_string()`, and compares identifiers directly. Token stream equality clones streams into vectors, checks length, then compares each token tree helper. Hashing tags token kinds, includes delimiter variants and stream terminators for groups, and hashes punctuation spacing, literal strings, and identifiers.

## Dependencies
It depends on `proc_macro2::{Delimiter, TokenStream, TokenTree}` and standard hashing traits.

## Integration points
These helpers are useful for feature-gated extra traits on AST nodes containing raw token streams or token trees, where derived equality/hash would not match Syn's structural expectations.

## Risks
Literal comparison via `to_string()` may treat differently constructed but text-identical literals as equal. Token stream cloning into vectors costs allocation and should not be used on hot paths without care.

## Test/build signals
Structural equality tests should include nested groups, none-delimited groups, joint vs alone punctuation, literal spelling, identifier equality, and stream length differences.
