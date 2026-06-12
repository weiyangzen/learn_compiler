# Research: sources/linux/rust/syn/whitespace.rs

## Purpose
Skips Rust whitespace and non-doc comments at the start of a string, preserving doc comments and returning the first non-skipped suffix.

## Important APIs/Data Structures
The API is `pub(crate) fn skip(&str) -> &str`; helper `is_whitespace(char)` extends `char::is_whitespace` with Rust-recognized left-to-right and right-to-left marks.

## Control Flow
`skip` loops over the leading bytes. It removes ordinary line comments except doc/inner doc comments, removes empty and nested block comments except doc/inner block comments, consumes ASCII whitespace, then consumes Unicode whitespace one char at a time. It returns the remaining string when it hits meaningful input or an unterminated block comment.

## Dependencies
Uses only Rust standard string/char APIs. It mirrors Rust lexer comment and whitespace rules rather than depending on proc-macro tokenization.

## Integration Points
This helper supports Syn parsing paths that need to ignore trivia while preserving documentation comments as attributes. It is relevant to text-level parsing before token-level parsing takes over.

## Risks
Comment classification is subtle: `///`, `//!`, `/**`, and `/*!` must not be skipped as ordinary comments, while `////` and `/***` are ordinary comments. Unterminated block comments return the original remainder rather than consuming invalid input.

## Test/Build Signals
Tests should cover nested block comments, doc-comment preservation, Unicode whitespace, empty comments, line comments without final newline, and unterminated comments. Build signal is regular Rust compilation with no feature-specific dependencies.
