# Research: sources/llvm-project/libc/test/src/math/smoke/FMaximumNumTest.h

## Purpose
`FMaximumNumTest.h` tests `fmaximum_num` variants: return the numerically larger operand while treating quiet NaN plus number as the number and raising invalid for signaling NaNs.

## Important APIs/Data Structures
`FMaximumNumTest<T>` derives from `FEnvSafeTest` and defines `FMaximumNumFunc = T (*)(T, T)`. It uses `FPBits` to verify exact NaN encodings and special constants from `DECLARE_SPECIAL_CONSTANTS(T)`. `LIST_FMAXIMUM_NUM_TESTS` emits concrete tests.

## Control Flow
`testNaN` is the densest path: it checks quiet-NaN fallback, signaling-NaN `FE_INVALID`, both-NaN results, and exact quiet-NaN bit patterns. `testInfArg`, `testNegInfArg`, and `testBothZero` cover ordered special values. `testRange` samples finite pairs and expects the larger operand.

## Dependencies
The header includes `CPP/algorithm.h`, `FPBits.h`, fenv-safe tests, FP matchers, and the unit-test framework.

## Integration Points
Concrete `fmaximum_num*` tests use this header through CMake `HDRS` entries. It complements `FMaximumTest.h`, which propagates NaN rather than using numeric fallback.

## Risks
Exact NaN bit-pattern assertions can fail if an implementation returns a different quiet NaN representation. The range test is sampled and excludes zero-zero pairs in favor of the dedicated zero test.

## Test/Build Signals
Passing tests indicate correct numeric maximum behavior, quiet-NaN fallback, signaling-NaN exception behavior, infinity ordering, and signed-zero results.
