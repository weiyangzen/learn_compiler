# Research: sources/gcc/libgrust/libproc_macro/lib.rs

## Purpose
Primary Rust implementation of GCC’s `proc_macro` crate, defining public token types, availability checks, parsing errors, and collection behavior on top of the bridge layer.

## Important APIs/Data Structures
Exports `Group`, `Delimiter`, `Ident`, `Literal`, `Punct`, `Spacing`, and `Span`; defines public `TokenTree`, `TokenStream`, and `LexError`; implements conversions from internal bridge token trees and iterator-based collection APIs.

## Control Flow
Client code checks `is_available`, constructs or parses token streams, converts bridge token trees into public enums, then uses standard iteration and extension traits to assemble output token streams.

## Dependencies
Depends on the internal `bridge` module tree plus wrapper modules `group`, `ident`, `literal`, `punct`, `span`, and `token_stream`.

## Integration Points
Integrates directly with GCC Rust’s proc-macro ABI surface and provides the API that procedural macro crates target.

## Risks
Many semantics are only as strong as the bridge layer beneath them, especially spans, parsing, and token formatting; there is also no local validation when converting internal tokens to public wrappers.

## Test/Build Signals
Build signals include the crate’s full public API surface and `FromStr` support, but the file itself contains no tests and several TODO markers for missing experimental APIs.
