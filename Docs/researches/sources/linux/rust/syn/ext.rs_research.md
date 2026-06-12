# Research: sources/linux/rust/syn/ext.rs

## Purpose

This file defines extension methods for foreign parsing-related types, currently focused on `proc_macro2::Ident`. It lets Syn parse and peek identifiers including Rust keywords and normalize raw identifiers.

## Important APIs and Data Structures

- `IdentExt` is a sealed trait implemented only for `proc_macro2::Ident`.
- `IdentExt::parse_any` parses any identifier token, including keywords.
- `IdentExt::peek_any` is a constant marker usable with `input.peek(Ident::peek_any)`.
- `IdentExt::unraw` removes an `r#` prefix from raw identifiers while preserving span.
- Private types `PeekFn` and `IdentAny` support the custom peek implementation.

## Control Flow

`parse_any` uses `ParseStream::step` and `cursor.ident()` to accept any identifier-like token. `unraw` converts the ident to a string, strips the `r#` prefix if present, and constructs a new ident at the same span. Peeking routes through `Peek for PeekFn` and `CustomToken for IdentAny`, where `peek` succeeds if the cursor exposes an identifier.

## Dependencies

The module depends on `Cursor`, `Result`, `ParseStream`, `Peek`, `CustomToken`, the sealed lookahead trait, and `proc_macro2::Ident`. It uses a private sealing module to prevent external implementations.

## Integration Points

Parsers use `Ident::parse_any` for syntactic positions that allow keywords as names, such as custom DSLs and some Rust grammar slots. `Expr::peek` and field parsing rely on keyword-inclusive identifier peeking in assigned files. `unraw` supports macro code generation where raw Rust identifiers need to become ordinary text fragments.

## Risks

Because `parse_any` accepts keywords, callers must use it only in grammar positions that really permit keyword identifiers. `unraw` may produce a string that is still not a valid identifier in a target language or context; it only removes Rust's raw marker. The sealed trait limits extension risk but also means functionality must be added in Syn itself.

## Test and Build Signals

Tests should cover parsing ordinary identifiers, Rust keywords, and raw identifiers; peeking with `Ident::peek_any`; and `unraw` span preservation. Integration tests with custom keywords and DSL parsers are useful because this trait is mainly an ergonomic parsing extension.
