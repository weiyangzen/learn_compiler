# Research: sources/gcc/libgrust/libproc_macro/bridge/token_stream.rs

## Purpose
Rust bridge implementation for proc-macro token streams, including FFI construction, extension, display, parsing, ownership, and clone/drop behavior.

## Important APIs/Data Structures
Defines bridge `TokenTree` and `TokenStream`, extern C functions for allocation and parsing, iterator-based constructors, `Extend` impls, `Display`, `FromStr`, `Clone`, and `Drop`.

## Control Flow
Callers build streams with capacity hints, push trees through FFI, flatten nested external streams in `from_iterator`, parse source strings through `TokenStream__from_string`, and display by walking raw slices separated by spaces except after punctuation.

## Dependencies
Depends on bridge variants for group, ident, punct, and literal, the C ABI implemented in `libproc_macro_internal/tokenstream.cc`, raw slices, and the public outer `TokenTree` and `TokenStream` wrappers.

## Integration Points
Integrates as the main owned token-stream buffer shared between the Rust API and the C++ runtime parser and macro entrypoints.

## Risks
Ownership and sizing are delicate: the struct stores raw pointers and sizes, and display formatting depends on punctuation heuristics rather than exact source reproduction; any mismatch with the C++ layout or symbol names breaks core macro traffic.

## Test/Build Signals
Build signals include a full set of extern hooks for create, parse, clone, and drop; no direct tests cover safety or formatting behavior.
