# Research: sources/linux/rust/syn/mac.rs

## Purpose

This file defines AST support for macro invocations: a macro path, bang token, delimiter, and body token stream. It provides delimiter span access, parsing of macro bodies and delimiters, `Parse for Macro`, and token printing.

## Important APIs/Data Structures

- `Macro` stores `path: Path`, `bang_token: Token![!]`, `delimiter: MacroDelimiter`, and raw body `tokens: TokenStream`.
- `MacroDelimiter` is an enum over `Paren`, `Brace`, and `Bracket` delimiter token structs.
- `MacroDelimiter::span()` returns the underlying `DelimSpan`; `is_brace()` identifies brace-delimited macros for semicolon rules in item/trait/impl/foreign contexts.
- `Macro::parse_body<T: Parse>()` and `parse_body_with<F: Parser>()` parse the body tokens with a selected parser and scoped close-delimiter span.
- `parse_delimiter(input)` consumes a single grouped token tree and returns the `MacroDelimiter` plus its inner token stream.

## Control Flow

- `Parse for Macro` parses a module-style path, `!`, then delegates delimiter extraction to `parse_delimiter`.
- `parse_delimiter` uses `input.step` and expects the next cursor token tree to be a `Group` with parenthesis, brace, or bracket delimiter; delimiter-less groups are rejected.
- `parse_body_with` calls `parse_scoped` with the closing delimiter span so empty-body and EOF errors can point to a useful location.
- Printing emits the path in module style, the bang token, and then surrounds the cloned body tokens with the original delimiter kind and span.

## Dependencies

- Uses `crate::path::Path`, token structs `Brace`, `Bracket`, and `Paren`, and `proc_macro2::{TokenStream, TokenTree, Delimiter}`.
- Parsing depends on `crate::parse::{Parse, ParseStream, Parser}`, `Result`, and `proc_macro2::extra::DelimSpan`.
- Printing depends on `crate::path::printing::print_path`, `PathStyle::Mod`, `token::printing::delim`, and `quote::ToTokens`.

## Integration Points

- Re-exported from `lib.rs` as `Macro` and `MacroDelimiter` for `full` or `derive` feature users.
- Embedded in `ItemMacro`, `ForeignItemMacro`, `TraitItemMacro`, `ImplItemMacro`, expression macro nodes, pattern/type macro nodes, and attributes.
- `parse_body` is the main public bridge from raw macro body tokens to typed custom parsers.
- `item.rs` uses `MacroDelimiter::is_brace()` to decide whether a macro item requires a trailing semicolon.

## Risks

- The body remains an uninterpreted `TokenStream` unless callers explicitly parse it; syntax inside macros is not validated by `Macro` itself.
- `parse_delimiter` rejects `Delimiter::None`, so invisible groups cannot represent macro bodies here.
- Body parsing clones `TokenStream`; this is usually cheap but may matter for very large macro bodies.
- Semicolon behavior for macro invocations depends on correct delimiter classification and downstream context-specific code.

## Test/Build Signals

- Tests should cover parsing and printing `m!()`, `m![]`, and `m!{}`, delimiter spans, body parsing success/failure, empty-body diagnostics, and semicolon rules in item contexts.
- Build signals require feature combinations of `parsing`, `printing`, and `full`/`derive`.
