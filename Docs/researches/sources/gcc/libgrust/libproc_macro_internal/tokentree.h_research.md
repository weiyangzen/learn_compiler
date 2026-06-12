# Research: sources/gcc/libgrust/libproc_macro_internal/tokentree.h

## Purpose
Header defining the tagged union used to store any proc-macro token on the C++ side.

## Important APIs/Data Structures
Defines `TokenTreeTag`, `TokenTreePayload`, `TokenTree`, overloaded `make_tokentree` factories, and `drop`.

## Control Flow
No runtime flow exists in the header beyond the declared constructors and destructor-like helper.

## Dependencies
Depends on `group.h`, `ident.h`, `punct.h`, and `literal.h`.

## Integration Points
Integrates as the element type inside `TokenStream` buffers and mirrors the Rust bridge `TokenTree` enum concept.

## Risks
Because payloads own heap-backed members in some variants, the plain union layout is efficient but easy to misuse in copies, clones, and moves.

## Test/Build Signals
Build signals are declaration-level only.
