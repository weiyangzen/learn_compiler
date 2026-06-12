# Research: sources/llvm-project/libc/test/src/math/NextAfterTest.h

## Purpose
Provides shared tests for nextafter-family adjacent floating-point stepping.

## Important APIs/Data Structures
NextAfterTestTemplate<T>, NextAfterFunc, FPBits, Sign, bit/type_traits helpers, and LIST_NEXTAFTER_TESTS.

## Control Flow
Checks NaN propagation and many boundary transitions: signed zeros, min/max subnormals, min/max normals, infinities, movement toward zero, and mantissa/exponent adjustments.

## Dependencies
Depends on math_macros, CPP bit/type_traits, FPUtil BasicOperations/FPBits, FEnvSafeTest, FPMatcher, and UnitTest.

## Integration Points
Used by nextafter variant tests in the math suite.

## Risks
The assertions are bit-level and format-sensitive. Exception/errno behavior around overflow or underflow is not the focus in this header.

## Test/Build Signals
Signals are TestNaN and TestBoundaries passing with exact FP bit expectations.
