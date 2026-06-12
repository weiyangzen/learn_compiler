# Research: sources/linux/rust/syn/verbatim.rs

## Purpose
Provides a token recovery helper for Syn parsers that need to preserve unsupported or ambiguous syntax as raw `TokenStream`.

## Important APIs/Data Structures
The only API is `pub(crate) fn between(begin: ParseStream, end: ParseStream) -> TokenStream`. It works over parse cursors and emits token trees between two positions.

## Control Flow
The function asserts both streams share a buffer, then walks token trees from `begin` to `end`. If the next token would cross the requested end due to a transparent `Delimiter::None` group, it descends into that group and continues; otherwise it panics on impossible boundary placement.

## Dependencies
Depends on `crate::parse::ParseStream`, `crate::buffer::{same_buffer, cmp_assuming_same_buffer}`, `proc_macro2::{Delimiter, TokenStream}`, `std::cmp::Ordering`, and `std::iter`.

## Integration Points
Used by type parsing and other Syn parsers to create `Verbatim` variants while retaining exact source tokens. It is especially important for syntax that crosses invisible groups introduced by macro expansion.

## Risks
The code relies on cursor ordering invariants and panics if an end cursor lies inside a real delimited group. Incorrect begin/end pairing would either panic or silently recover the wrong token range.

## Test/Build Signals
Useful tests include unsupported syntax recovery, macro-expanded none-delimited groups, and parser fallbacks that return verbatim nodes. Build requires the parsing infrastructure that exposes `ParseStream` cursors.
