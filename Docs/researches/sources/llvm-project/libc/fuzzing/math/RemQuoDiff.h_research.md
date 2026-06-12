# Research: sources/llvm-project/libc/fuzzing/math/RemQuoDiff.h

## Purpose
Provides a template helper for differential fuzzing of `remquo`-style functions.

## Important APIs/data structures
Defines `RemQuoFunc<T>` as `T (*)(T, T, int *)` and `RemQuoDiff` to compare two implementations.

## Control flow
The helper reads two `T` values from input bytes, calls both functions, compares NaN/inf state, checks the low three quotient bits, and traps if quotient or remainder bits differ.

## Dependencies
Depends on `FPBits`, math macros, and standard size/integer types.

## Integration points
Used by `math_differential_fuzz.cpp` for float, double, and long double `remquo` variants.

## Risks
The input is read through `reinterpret_cast`, so alignment and object representation assumptions matter. Only low three quotient bits are compared, matching `remquo` requirements.

## Test/build signals
Differential fuzzing traps on mismatched remainder bits, NaN/inf state, or quotient low-bit results.
