# Research: sources/gcc/libgrust/libproc_macro_internal/tokentree.cc

## Purpose
C++ implementation of tagged-union token-tree construction and teardown for the proc-macro bridge runtime.

## Important APIs/Data Structures
Implements overloaded `TokenTree::make_tokentree` constructors for groups, identifiers, punctuation, and literals, plus `TokenTree::drop`.

## Control Flow
Each constructor fills the union payload for its variant, and `drop` switches on `tag` to dispatch ownership cleanup for groups, identifiers, and literals while punctuation needs no heap teardown.

## Dependencies
Depends on `tokentree.h` and the drop helpers in grouped payload types.

## Integration Points
Integrates with token-stream storage, parsing, cloning, and Rust bridge conversion.

## Risks
The union-based design makes copying cheap but ownership subtle; if token trees are copied without deep-cloning owned variants, `drop` will free shared payloads multiple times.

## Test/Build Signals
Build signals are limited to successful compilation and linkage with payload helpers.
