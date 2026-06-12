# Research: sources/llvm-project/libc/test/src/math/ModfTest.h

## Purpose
Provides shared tests for modf-family split into integral and fractional parts.

## Important APIs/Data Structures
ModfTest<T>, ModfFunc, LIST_MODF_TESTS, FPUtil abs/trunc helpers, and special constants.

## Control Flow
Checks zeros, infinities, NaN, integral inputs, representative fractions, then samples finite values and verifies abs(frac)<1, trunc(x)==integral, and integral+frac==x.

## Dependencies
Depends on FPUtil BasicOperations and NearestIntegerOperations, FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, and math_macros.

## Integration Points
Used by modf variant tests registered in math/CMakeLists.txt.

## Risks
The file banner says floor, and the macro emits RoundedNubmers for integer cases. Equality integral+frac==x can be sensitive for unusual formats.

## Test/Build Signals
Signals are SpecialNumbers, RoundedNubmers, Fractions, and Range passing.
