# Research: sources/gcc/libgrust/libproc_macro/bridge/literal.rs

## Purpose
Rust bridge implementation of literal constructors, formatting, and string parsing on top of the C++ runtime representation.

## Important APIs/Data Structures
Defines `LitKind`, `Literal`, numeric-constructor macros, string and byte-string constructors, span accessors, `Display`, and `FromStr` using `Literal__from_string`.

## Control Flow
Most constructors build the mirrored struct locally with `FFIString` payloads, `Display` reconstructs Rust literal syntax based on `LitKind`, and parsing delegates to the C++ lexer via an out-parameter.

## Dependencies
Depends on `FFIString`, `Span`, the `LexError` type from the outer crate, and the C++ parser entrypoint.

## Integration Points
Integrates with the public `proc_macro::Literal` wrapper and with the internal runtime lexer hooked through `registration.h` function pointers.

## Risks
Literal parsing and formatting have semantic edge cases: float constructors normalize `.0` manually, and behavior relies on the external lexer for correctness; ABI mismatches in `LitKind` would corrupt parsing results.

## Test/Build Signals
Build signals are the rich constructor surface and extern parser hook; there are no inline tests for round-trips or suffix handling.
