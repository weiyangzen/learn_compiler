# Research: sources/linux/rust/syn/punctuated.rs

## Purpose
This file defines `Punctuated<T, P>`, Syn's generic representation for sequences of syntax nodes separated by punctuation, such as path segments, function arguments, fields, and bounds.

## Important APIs/data structures
- `Punctuated<T, P>` stores `(T, P)` pairs in `inner` and one possible unpunctuated final `T` in `last`.
- `Pair<T, P>` is either `Punctuated(T, P)` or `End(T)`.
- Iterators include `Pairs`, `PairsMut`, `IntoPairs`, `IntoIter`, `Iter`, and `IterMut`.
- Mutation APIs include `push_value`, `push_punct`, `push`, `insert`, `pop`, `pop_punct`, and `clear`.
- Parser APIs include `parse_terminated`, `parse_terminated_with`, `parse_separated_nonempty`, and `parse_separated_nonempty_with`.

## Control flow
The storage invariant is that `last.is_none()` means empty or trailing-punctuated. `push_value` requires empty-or-trailing state; `push_punct` moves `last` into `inner`. Parsing alternates value and punctuation until either stream end or missing separator, depending on parser mode.

## Dependencies
It depends on `drops::{NoDrop, TrivialDrop}`, optional `Parse`/`Token`, and optional `quote::ToTokens`.

## Integration points
Nearly every AST list in this subset uses it: paths, generic args, patterns, fields, statements through nested nodes, and parse helpers like `ParseBuffer::parse_terminated`.

## Risks
Misusing `push_value` and `push_punct` panics. `extend` with `Pair::End` followed by more items panics. Parser choice matters because terminated parsing consumes the full stream while separated-nonempty can stop early.

## Test/build signals
Feature gates cover parsing, printing, clone, extra traits, fold, full, and derive. Iterator correctness and trailing punctuation behavior are key build-time and test-time assumptions.
