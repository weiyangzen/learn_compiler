# Research: sources/linux/rust/proc-macro2/parse.rs

## Purpose
This file implements the fallback lexer/parser that converts Rust token text into a fallback `TokenStream`. It is used outside procedural macro contexts and by fallback literal parsing.

## Important APIs/data structures
`Cursor<'a>` tracks the remaining input string and, under `span_locations`, a character offset. `Reject` is the lightweight parse failure marker. The principal entry point is `token_stream(Cursor) -> Result<TokenStream, LexError>`. Supporting parsers cover identifiers, raw identifiers, literals, punctuation, doc comments, delimiters, comments, whitespace, escapes, numeric bases, and string suffixes.

## Control flow
`token_stream` loops over input, first skipping whitespace and non-doc comments, then converting doc comments into `#[doc = "..."]` tokens, then dispatching on delimiter open/close or `leaf_token`. Nested delimiter groups are handled with a stack of previous builders. Literal parsing tries string, byte string, C string, byte, char, float, and int in order. Punctuation assigns `Joint` spacing when another punct follows and treats lifetimes as joint apostrophes when valid.

## Dependencies
The parser depends on the fallback token types, `TokenStreamBuilder`, identifier classification helpers, public `Delimiter`, `Punct`, `Spacing`, and `TokenTree`, plus `core::char` and string iterator types.

## Integration points
Fallback `TokenStream::from_str_checked` and `Literal::from_str_checked` use this parser. `quote` can indirectly rely on this path when hidden runtime helpers parse token text outside a proc-macro context. Doc comment handling aligns fallback streams with rustc and macro_rules behavior by producing doc attributes.

## Risks
Rust lexical syntax evolves, so vendored parser drift can reject or mis-tokenize newer forms. The file has many edge cases around raw string delimiter limits, C strings, CRLF handling, nested comments, lifetimes, numeric suffixes, and macro expansion error text. Span offsets count characters, not bytes, under `span_locations`.

## Test/build signals
No tests live in the file. Meaningful signals are successful parsing of quote/syn-generated token text, compile-time feature coverage for `span_locations`, and downstream tests exercising literal, doc comment, delimiter, and lifetime parsing.
