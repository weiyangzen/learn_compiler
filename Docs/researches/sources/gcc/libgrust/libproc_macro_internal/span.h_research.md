# Research: sources/gcc/libgrust/libproc_macro_internal/span.h

## Purpose
Header declaring the C++ span payload shared across proc-macro bridge token types.

## Important APIs/Data Structures
Defines `Span { start, end }` plus `make_span` and `make_unknown`.

## Control Flow
Declarative only; implementation details live in `span.cc` and callers treat the struct as a plain value object.

## Dependencies
Depends only on `<cstdint>`.

## Integration Points
Integrates with groups, identifiers, punctuation, literals, and token trees, and is mirrored conceptually by the Rust bridge span wrapper.

## Risks
The representation is intentionally simplistic and not yet tied to GCC’s richer source-location model, so downstream semantics remain weak.

## Test/Build Signals
Build signals are declaration-only.
