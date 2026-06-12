# Research: sources/linux/rust/syn/parse_quote.rs

## Purpose
This file implements `parse_quote!` and `parse_quote_spanned!`, which quote tokens and immediately parse them into an inferred Syn syntax tree type.

## Important APIs/data structures
- `parse_quote!` wraps `quote::quote!` and delegates to hidden `__private::parse_quote`.
- `parse_quote_spanned!` combines `quote_spanned!` with the same parser path.
- `ParseQuote` abstracts types accepted by this macro.
- Blanket `ParseQuote for T: Parse` handles ordinary syntax nodes.
- Special `ParseQuote` impls cover `Attribute`, `Vec<Attribute>`, `Field`, `Pat`, `Box<Pat>`, `Punctuated<T, P>`, `Vec<Stmt>`, and `Vec<Arm>`.

## Control flow
The macro builds a `proc_macro2::TokenStream`, selects `T::parse` through `ParseQuote`, calls `Parser::parse2`, and panics on parse error. Special-case impls choose context-sensitive grammars that do not have a single default `Parse` impl.

## Dependencies
It depends on `quote`, `Parse`, `Parser`, `Punctuated`, token definitions, and feature-gated AST modules such as `attr`, `stmt`, `pat`, and `field` types.

## Integration points
It is used by tests, code generation helpers, and procedural macro implementations that construct Syn nodes from inline Rust syntax.

## Risks
Failure panics rather than returning `Result`, so callers must only use syntactically valid quoted input. Special-case behavior must stay aligned with Rust grammar and Syn parser choices.

## Test/build signals
Available only with parsing and printing features. Feature gates also select `full` and `derive` support for AST-specific special cases.
