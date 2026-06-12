# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_integral.h

## Purpose
Classifies integral types.

## Important APIs/Data Structures
`is_integral<T>` and `_v`.

## Control Flow
Compares unqualified type against bool, character, standard signed/unsigned integers, and configured extended integer types.

## Dependencies
Depends on cv removal and type property macros.

## Integration Points
Used throughout constraints, byte shifts, atomics, limits, and numeric code.

## Risks
Target-specific character and 128-bit type availability must match config.

## Test/Build Signals
Static assertions for all supported integer families and non-integrals.
