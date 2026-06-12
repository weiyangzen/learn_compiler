# Research: sources/gcc/libgrust/libproc_macro/bridge/group.rs

## Purpose
Rust bridge representation for delimited token groups before they are wrapped by the public `proc_macro::Group` type.

## Important APIs/Data Structures
Defines `Group` with `delimiter`, `stream`, and `span` fields plus constructors, accessors, `set_span`, and `Display` formatting that prints delimiters around the inner stream.

## Control Flow
Construction stores the delimiter and stream, `stream()` clones the nested token stream, and `Display` emits open delimiter, inner stream, then closing delimiter.

## Dependencies
Depends on `bridge::span::Span`, `bridge::token_stream::TokenStream`, and the public `Delimiter` enum imported from the outer crate.

## Integration Points
Integrates downward with the public wrapper in `libproc_macro/group.rs` and upward with the C++ `Group` layout via `repr(C)` compatibility.

## Risks
`set_span` currently ignores its argument, so public APIs can appear to succeed while span metadata remains unchanged, weakening macro hygiene and diagnostics.

## Test/Build Signals
Build signals are only trait impls and field layout; there are no tests and the ignored setter is an obvious unfinished path.
