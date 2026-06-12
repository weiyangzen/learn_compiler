# Research: sources/linux/rust/syn/parse.rs

## Purpose
This file is Syn's core parsing interface. It defines how token streams become syntax tree nodes through `Parse`, `ParseStream`, `ParseBuffer`, and `Parser`, and it owns the cursor advancement and full-consumption checks used by public parsing entry points.

## Important APIs/data structures
- `Parse` is the trait for types with one default parser.
- `ParseStream<'a>` is `&'a ParseBuffer<'a>`.
- `ParseBuffer` stores a `Cursor` in a `Cell`, plus scope span and shared unexpected-token tracking.
- `StepCursor` supports low-level speculative cursor movement in `ParseBuffer::step`.
- `Parser` adapts parser functions to `parse2`, `parse`, and `parse_str`.
- `Nothing` parses no tokens and relies on `Parser` full-consumption validation.

## Control flow
Parsing starts by buffering a `TokenStream` into `TokenBuffer`, creating a `ParseBuffer`, invoking a parser function, checking delimiter/unexpected-token state, then rejecting any remaining tokens. `ParseBuffer` methods wrap common flow: `parse`, `call`, `peek`, `peek2`, `peek3`, `fork`, `step`, `lookahead1`, `is_empty`, and `parse_terminated`. `step` updates the real cursor only after the supplied closure returns success.

## Dependencies
It depends on `buffer::Cursor` and `TokenBuffer`, `error`, `lookahead`, `punctuated::Punctuated`, `token::Token`, `proc_macro2`, and optional `quote::ToTokens`.

## Integration points
This file backs `syn::parse`, `syn::parse2`, `syn::parse_str`, `parse_macro_input!`, `parse_quote!`, token parsing, and every AST `Parse` implementation.

## Risks
The lifetime-covariance workaround uses `mem::transmute` and relies on strict internal invariants. Forked parsing can become expensive if callers parse large token ranges repeatedly. Unexpected delimiter reporting depends on `Drop` and shared `Unexpected` chains.

## Test/build signals
Most examples are doc-testable. Feature gates include `parsing`, `proc-macro`, `printing`, `clone-impls`, and `extra-traits`. Successful builds need cursor lifetime assumptions and full-consumption errors to remain stable.
