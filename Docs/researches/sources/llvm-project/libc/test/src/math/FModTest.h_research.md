# Research: sources/llvm-project/libc/test/src/math/FModTest.h

## Purpose
Provides shared tests for fmod-family remainder behavior, including errno and floating exception expectations.

## Important APIs/Data Structures
FmodTest<T>, FModFunc, LIST_FMOD_TESTS, TEST_SPECIAL macro, FPBits constants, and errno/exception assertions.

## Control Flow
testSpecialNumbers enumerates zero, infinity, NaN, and domain-error combinations; testRegularExtreme checks selected extreme regular values with type-conditional double-width coverage.

## Dependencies
Depends on errno_macros, math_macros, FPUtil BasicOperations and NearestIntegerOperations, FEnvSafeTest, FPMatcher, and UnitTest.

## Integration Points
Used by fmod and fmodf math CMake entries, both marked UNIT_TEST_ONLY in the observed CMake section.

## Risks
Domain-error behavior is sensitive to math_errhandling and errno/exception support. The extreme-value list is curated rather than range-sampled.

## Test/Build Signals
Signals are SpecialNumbers and RegularExtreme passing with expected errno and FP exception state.
