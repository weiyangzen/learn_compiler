# Research: sources/llvm-project/libc/test/src/math/smoke/IsCanonicalTest.h

## Purpose
This header checks iscanonical-family functions over standard special values and ordinary finite values.

## Important APIs/Data Structures
IsCanonicalTest<T> is an FEnvSafeTest fixture with IsCanonicalFunc as int (*)(T). It uses DECLARE_SPECIAL_CONSTANTS for NaNs, infinities, denormals, extrema, and zeros. LIST_ISCANONICAL_TESTS creates SpecialNumbers and RoundedNubmers test cases.

## Control Flow
testSpecialNumbers calls the predicate on each special constant and expects all listed values except signaling NaNs to be canonical. testRoundedNumbers checks representative exact finite values.

## Dependencies
Dependencies are FEnvSafeTest, FPMatcher, UnitTest, and the libc math macro environment that defines the constants.

## Integration Points
The macro is included by typed smoke tests for iscanonical variants and directly binds the function symbol into TEST_F methods.

## Risks
The main risk is format-specific interpretation of signaling NaNs and canonical encodings. The test name typo RoundedNubmers is harmless but part of the emitted test name.

## Test/Build Signals
Signals are integer 1/0 predicate results with no exception expectations: quiet NaNs and finite values canonical, signaling NaNs noncanonical.
