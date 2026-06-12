# Research: sources/linux/rust/syn/lookahead.rs

## Purpose

This file implements `Lookahead1`, the parser helper for checking one-token alternatives while accumulating useful expected-token diagnostics. It also defines the sealed `Peek` trait, the `End` pseudo-token for end-of-stream peeking, and the marker machinery that allows `Token![...]`, `Ident`, `Lifetime`, and other Syn token-like constructors to participate in lookahead.

## Important APIs/Data Structures

- `Lookahead1<'a>` stores the parse scope span, a `Cursor<'a>`, and a `RefCell<Vec<&'static str>>` of failed comparisons.
- `new(scope, cursor)` constructs a lookahead object for `ParseBuffer::lookahead1`.
- `Lookahead1::peek<T: Peek>(&self, token: T) -> bool` tests the requested token without consuming input and records the token display string when it does not match.
- `Lookahead1::error(self) -> Error` formats diagnostics such as unexpected end, unexpected token, expected one token, expected either token, or expected one of several tokens.
- `Peek` is sealed and exposes an associated `Token: token::Token`.
- `End` is a pseudo-token whose `CustomToken::peek` checks `cursor.eof()` and whose display is adjusted to the current closing delimiter.
- `TokenMarker` is an uninhabited marker passed through token constructor functions.

## Control Flow

- Each `peek` call delegates to `peek_impl`, which runs the target token's `peek` function on the stored cursor. On failure, it pushes the token's display string.
- `error` consumes the lookahead, adjusts the special `End` display from `)` to `)`, `}`, or `]` depending on `cursor.scope_delimiter()`, removes it for delimiter-less scopes, then builds the final message.
- If no comparisons were recorded, `error` reports `unexpected end of input` at the scope span for EOF, otherwise `unexpected token` at the cursor span.
- Function-like token constructors implement `Peek` when they can produce a `Token`; `End` directly implements both `Peek` and `CustomToken`.

## Dependencies

- Uses `crate::buffer::Cursor`, `crate::error::{self, Error}`, `crate::sealed::lookahead::Sealed`, `crate::span::IntoSpans`, and `crate::token::{CustomToken, Token}`.
- Uses `proc_macro2::{Delimiter, Span}` and `std::cell::RefCell`.

## Integration Points

- `ParseStream::lookahead1()` uses this module to drive parser dispatch across Syn.
- Parsers in `item.rs`, `meta.rs`, `op.rs`, and many other modules rely on `lookahead.peek(...)` followed by `lookahead.error()` for consistent errors.
- Token modules and syntax node modules expose hidden marker functions so `Ident`, `Lifetime`, `LitStr`, and `Token![...]` can all be used as lookahead arguments.
- `End` integrates with `peek2`/`peek3` style parse decisions for trailing separators and empty nested streams.

## Risks

- Reusing one lookahead object across unrelated decisions can pollute error messages with alternatives from earlier branches.
- Duplicate failed comparisons are not deduplicated, so careless parser code can produce repetitive expected-token lists.
- The `End` display starts as `)` and is rewritten based on scope; incorrect cursor scope information would make close-delimiter diagnostics inaccurate.
- The trait is sealed, so external crates cannot add new lookahead token categories except through Syn's provided custom token mechanisms.

## Test/Build Signals

- Tests should exercise one, two, and many alternatives; no-comparison errors; EOF errors; delimiter-specific `End` messages; and non-consuming behavior after the source parse stream advances.
- Build requires the `parsing` feature. Diagnostic tests are the strongest signal because this file's main behavior is error quality.
