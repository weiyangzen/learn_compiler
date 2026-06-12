# Research: sources/llvm-project/libc/test/src/math/smoke/FMinimumNumTest.h

## Purpose
`FMinimumNumTest.h` tests `fminimum_num` variants: return the numerically smaller operand, fall back to numbers for quiet NaN pairs, and raise invalid for signaling NaNs.

## Important APIs/Data Structures
`FMinimumNumTest<T>` derives from `FEnvSafeTest` and defines `FMinimumNumFunc = T (*)(T, T)`. It uses `FPBits` for exact NaN result checks and special constants from `DECLARE_SPECIAL_CONSTANTS(T)`. `LIST_FMINIMUM_NUM_TESTS` emits the test suite.

## Control Flow
`testNaN` covers quiet-NaN fallback, signaling-NaN `FE_INVALID`, both-NaN results, and NaN bit-pattern assertions. `testInfArg`, `testNegInfArg`, and `testBothZero` cover ordered special values. `testRange` samples finite pairs and expects the smaller operand.

## Dependencies
The header includes `CPP/algorithm.h`, `FPBits.h`, fenv-safe tests, FP matchers, and the unit-test framework.

## Integration Points
Concrete `fminimum_num*` tests include this header and are registered by the smoke CMake file. It complements `FMinimumTest.h`, which propagates NaNs.

## Risks
NaN bit-pattern checks may reject otherwise reasonable canonicalization choices if they differ from the template expectation. The finite range is sampled and excludes zero-zero cases handled separately.

## Test/Build Signals
Passing tests indicate correct numeric minimum behavior, quiet-NaN fallback, signaling-NaN exception behavior, infinity ordering, and signed-zero behavior.
