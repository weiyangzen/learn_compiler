# Research: sources/llvm-project/libc/src/__support/FPUtil/triple_double.h

## Purpose
Defines a tiny `TripleDouble` aggregate for algorithms that represent an extended-precision value as three double components.

## Important APIs/Data Structures
The only data structure is `fputil::TripleDouble` with fields `lo`, `mid`, and `hi`, all default-initialized to `0.0`.

## Control Flow
There is no runtime control flow; this is a structural header.

## Dependencies
It only depends on libc config macros.

## Integration Points
Higher-precision math routines can include this as a shared representation for triple-double expansions.

## Risks
The type carries no invariants or normalization helpers, so users must preserve ordering, non-overlap, and error bounds themselves. Field order is low-to-high, which callers must observe.

## Test/Build Signals
Build coverage is include-level. Tests belong with algorithms that consume `TripleDouble`, checking that they maintain expansion invariants.
