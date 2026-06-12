# Research: sources/linux/rust/syn/token.rs

## Purpose
This file defines Syn's token marker types for Rust keywords, punctuation, and delimiters, plus the `Token!` macro used by AST fields, parsers, and printers.

## Important APIs/data structures
- `Token` is a sealed parsing trait with hidden `peek` and `display`.
- `private::WithSpan` supports `.span` access for single-span punctuation.
- Macros generate keyword structs, punctuation structs, delimiter structs, constructors, defaults, parse/peek/print impls, and trait impls.
- Special tokens include `Underscore` and none-delimited `Group`.
- `Token!` maps token syntax like `[struct]`, `[::]`, and `[_]` to concrete token types.
- Hidden `parsing` and `printing` modules implement keyword/punct parsing and token emission.

## Control flow
Generated parsers use `ParseStream::step` to match identifiers for keywords or joint punctuation sequences for multi-character operators. Generated printers emit identifiers, punct streams with joint spacing except the final character, or groups with stored delimiter spans.

## Dependencies
It depends on `Cursor`, `Parse`, `ParseStream`, `Lifetime`, `IntoSpans`, `proc_macro2`, `quote`, and optional trait modules.

## Integration points
All AST source files use `Token![...]` fields and `input.peek(Token![...])` checks. Delimiter tokens are integrated with `parenthesized!`, `bracketed!`, and `braced!` macros outside this file.

## Risks
Multi-character punctuation parsing depends on `Spacing::Joint`. Token names must stay synchronized with Rust syntax and the exported `Token!` macro. Synthetic default spans may reduce diagnostic precision.

## Test/build signals
Feature gates include parsing, printing, clone impls, and extra traits. Parser tests should cover keywords, contextual underscore parsing, delimiters, and all joint punctuation spellings.
