# Research: sources/llvm-project/libc/test/src/math/FrexpTest.h

## Purpose
Provides shared tests for frexp-family mantissa/exponent decomposition.

## Important APIs/Data Structures
FrexpTest<T>, FrexpFunc, HIDDEN_BIT, LIST_FREXP_TESTS, and MPFR Operation::Frexp result comparison.

## Control Flow
Checks NaN/infinities/zeros, powers of two, selected integers, then samples finite values and verifies mantissa magnitude bounds plus MPFR agreement.

## Dependencies
Depends on FPUtil BasicOperations, FEnvSafeTest, FPMatcher, UnitTest, MPFRUtils, and math_macros.

## Integration Points
Used by frexp variant test sources registered in math/CMakeLists.txt.

## Risks
The range test skips zero, inf, and NaN; exponent correctness for skipped values depends on special-number cases.

## Test/Build Signals
Signals are SpecialNumbers, PowersOfTwo, SomeIntegers, and InRange passing.
