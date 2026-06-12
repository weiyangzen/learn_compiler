# Research: sources/llvm-project/libc/test/src/math/HypotTest.h

## Purpose
Provides shared tests for hypot-family Euclidean norm functions.

## Important APIs/Data Structures
HypotTestTemplate<T>, Func, FPBits bounds, mpfr::BinaryInput, and helper methods for special, subnormal, normal, and explicit input-list cases.

## Control Flow
Checks NaN/infinity behavior, compares selected special inputs to MPFR across all rounding modes, then samples scaled subnormal and normal pairs and optional caller-provided input lists.

## Dependencies
Depends on FPBits, FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, and math_macros.

## Integration Points
Used by hypot variant tests registered from math/CMakeLists.txt outside the listed excerpt.

## Risks
Scaling for subnormals differs for small types, and sampled loops are not exhaustive. Overflow/underflow behavior relies on MPFR comparison tolerance.

## Test/Build Signals
Signals are consumer tests passing special numbers, sampled ranges, and any explicit input lists.
