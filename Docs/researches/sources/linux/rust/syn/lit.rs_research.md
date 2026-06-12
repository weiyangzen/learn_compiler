# Research: sources/linux/rust/syn/lit.rs

## Purpose

This file defines Syn's literal AST. It classifies Rust literals into structured variants, provides constructors and value accessors, parses literal tokens and booleans, handles negative numeric literals, implements optional trait support, and prints literals back to tokens.

## Important APIs/Data Structures

- `Lit` is a non-exhaustive enum with `Str`, `ByteStr`, `CStr`, `Byte`, `Char`, `Int`, `Float`, `Bool`, and `Verbatim`.
- `LitStr`, `LitByteStr`, `LitCStr`, `LitByte`, and `LitChar` wrap `LitRepr { token: Literal, suffix: Box<str> }`.
- `LitInt` wraps `LitIntRepr { token, digits, suffix }`; `LitFloat` wraps `LitFloatRepr { token, digits, suffix }`. Stored `digits` are normalized base-10 strings with underscores removed and signs preserved as applicable.
- `LitBool` stores `value: bool` and `span: Span`; `token()` constructs an ident token of `true` or `false`.
- Constructors include `new` for all structured literals, `From<Literal>` for `LitInt` and `LitFloat`, `Lit::new` inside the `value` module, and span/suffix/token accessors.
- `LitStr::parse` and `parse_with` parse Rust syntax from the contents of a string literal, respanning every token tree to the literal span.
- Hidden lookahead constructors and `Token` impls let parsers peek literal categories.
- `StrStyle` represents cooked versus raw string styles for internal use.

## Control Flow

- `Parse for Lit` first consumes a `proc_macro2::Literal`, then delegates to `Lit::new`; if no literal exists, it recognizes boolean identifiers; if it sees `-`, it attempts `parse_negative_lit`.
- Category-specific `Parse` impls parse `Lit` and match the expected variant, using a forked stream for category-specific error spans.
- `Lit::new` classifies a literal by its string representation prefix: string/raw string, byte string, C string, byte, char, integer, float, boolean, or special verbatim error literal.
- Value extraction reparses `Literal::to_string()` using `value` helpers. Cooked strings/bytes/C strings interpret escapes and line continuations; raw forms locate delimiters and suffixes; numeric parsers normalize digits and suffixes.
- `LitStr::parse_with` parses the literal value into a `TokenStream`, recursively replaces every span with the original literal span, calls `parse_scoped`, then rejects unexpected string suffixes.
- Printing for structured literals forwards the stored `Literal`; booleans append a synthesized ident.

## Dependencies

- Uses `proc_macro2::{Ident, Literal, Span, TokenStream, TokenTree}` and `quote::{ToTokens, TokenStreamExt}`.
- Uses `std::ffi::{CStr, CString}`, formatting traits, hashing under `extra-traits`, and `FromStr`.
- Internal dependencies include `bigint::BigInt` for integer base conversion, `parse::{Parse, Parser, Unexpected}`, `lookahead`, `token`, and `Error/Result`.

## Integration Points

- Re-exported from `lib.rs` as `Lit`, `LitStr`, `LitByteStr`, `LitCStr`, `LitByte`, `LitChar`, `LitInt`, `LitFloat`, and `LitBool`; `StrStyle` is hidden re-exported.
- Used by expressions, attributes/meta parsing, item parsing for `extern "ABI"`, and custom parsers that inspect literal values.
- `LitStr::parse_with` is a key integration point for attributes that encode Rust syntax inside strings, using the crate parse infrastructure while preserving useful spans.
- Literal token peeking integrates with `lookahead.rs` and `Token` so parser dispatch can say `lookahead.peek(LitStr)` or `input.peek(Lit)`.

## Risks

- The value parsers assume literals came from Rust's lexer or `proc_macro2`; malformed escape sequences cause panics through `assert!`, `unwrap`, or explicit `panic!` rather than returning `Result`.
- Classification relies on `Literal::to_string()` formatting. Changes in `proc_macro2` display output can affect suffix extraction or category detection.
- `LitInt::new`, `LitFloat::new`, and `From<Literal>` panic on nonmatching input.
- `LitStr::parse_with` rejects suffixes only after parsing the string contents, so an invalid suffix error can be delayed behind content parse errors.
- `CString::new(...).unwrap()` depends on the parser rejecting or panicking on interior nul escapes for C strings.

## Test/Build Signals

- Tests should cover cooked/raw strings, byte strings, C strings, byte/char escapes, suffix preservation, integer bases, underscores, negative literals, float exponents, boolean parsing, and verbatim error literal handling.
- Span tests should verify `LitStr::parse_with` respans nested groups and rejects suffixes.
- Build coverage should include `parsing`, `printing`, `clone-impls`, and `extra-traits`, because the file contains substantial feature-gated behavior.
