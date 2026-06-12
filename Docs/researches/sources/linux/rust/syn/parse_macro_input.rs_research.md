# Research: sources/linux/rust/syn/parse_macro_input.rs

## Purpose
This file exposes `parse_macro_input!`, the macro intended for procedural macro entry points that parse `proc_macro::TokenStream` input and convert parse failures into compiler errors.

## Important APIs/data structures
- `parse_macro_input!($tokens as $ty)` calls `$crate::parse::<$ty>`.
- `parse_macro_input!($tokens with $parser)` calls `Parser::parse`.
- `parse_macro_input!($tokens)` defaults to `as _`.
- Errors are converted with `err.to_compile_error()` and returned as `proc_macro::TokenStream`.

## Control flow
The macro expands to a `match` on parser result. On `Ok`, it yields the parsed syntax tree. On `Err`, it immediately returns from the surrounding proc macro function with a compile-error token stream, so the calling function must return `proc_macro::TokenStream`.

## Dependencies
It depends on the parsing functions and `Parser` trait from `parse.rs`, plus the private reexports in `$crate::__private` for `Ok`, `Err`, and `TokenStream`.

## Integration points
This is the bridge from compiler-provided proc macro input into Syn parsers. It is referenced by parse module documentation and used by downstream procedural macro authors for both default `Parse` implementations and context-specific parser functions.

## Risks
The early `return` behavior is macro-context-sensitive and fails outside functions returning `proc_macro::TokenStream`. The macro requires an identifier tokenstream binding rather than an arbitrary expression.

## Test/build signals
Documentation examples cover default and custom parser forms. The macro is gated for parsing plus proc-macro support through `cfg_attr(docsrs, doc(cfg(...)))`.
