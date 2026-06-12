# Research: sources/linux/rust/quote/runtime.rs

## Purpose
This file contains hidden runtime helpers used by the `quote!`, `quote_spanned!`, and `format_ident!` macros after macro_rules expansion.

## Important APIs/data structures
It re-exports hidden aliases for `Delimiter`, `Span`, and `TokenStream`. It defines repetition marker types `HasIterator` and `ThereIsNoIteratorInRepetition`, `RepInterp<T>`, repetition extension traits, span adapter `get_span`, token constructors such as `push_group`, `push_ident`, `push_lifetime`, many generated `push_*` punctuation helpers, `mk_ident`, and `IdentFragmentAdapter<T>`.

## Control flow
Repetition helpers decide whether a repeated interpolation contains any iterator and provide idempotent `quote_into_iter` conversions for iterators, slices, arrays, vectors, sets, and non-iterable `ToTokens` values. Token push helpers append proc_macro2 groups, identifiers, lifetimes, and punctuation. Spanned variants set spans on all created tokens, and `parse_spanned` recursively respans parsed token trees.

## Dependencies
The file depends on `quote::{IdentFragment, ToTokens, TokenStreamExt}`, `proc_macro2::{Group, Ident, Punct, Spacing, TokenTree}`, `alloc::format`, `alloc::collections::BTreeSet`, `core::fmt`, `core::iter`, and `core::ops::BitOr`.

## Integration points
Every nontrivial quote macro expansion calls these functions via `$crate::__private`. `format_ident!` uses `mk_ident` and `IdentFragmentAdapter`. `quote_spanned!` uses `get_span` to accept either `Span` or `DelimSpan`-like inputs.

## Risks
This module is hidden but effectively part of the macro ABI for this crate. Any rename or signature change must match macro definitions in `lib.rs`. `parse` and `parse_spanned` call `.expect("invalid token stream")`, so invalid hardcoded token strings panic. Repetition trait ambiguity is managed by splitting traits; changing impls can break macro type inference.

## Test/build signals
Signals come from successful expansion of quote macros across repetition forms, spanned quoting, punctuation tokens, raw identifiers, lifetimes, and `format_ident!` output. The macro documentation examples in `lib.rs` and `format.rs` cover many paths.
