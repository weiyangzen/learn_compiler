# Research: sources/llvm-project/libc/test/src/math/smoke/FMinimumTest.h

## Purpose
`FMinimumTest.h` defines smoke tests for `fminimum` variants, which return the smaller operand while propagating NaN if either input is NaN.

## Important APIs/Data Structures
`FMinimumTest<T>` derives from `FEnvSafeTest` and defines `FMinimumFunc = T (*)(T, T)`. It uses type-specific special constants and storage metadata from `DECLARE_SPECIAL_CONSTANTS(T)`. `LIST_FMINIMUM_TESTS` emits concrete tests.

## Control Flow
`testNaN` expects NaN for all pairs involving NaN. `testInfArg` and `testNegInfArg` define ordering for positive and negative infinity. `testBothZero` checks that negative zero wins in mixed zero pairs. `testRange` samples finite raw encodings and expects the smaller value.

## Dependencies
The header includes `CPP/algorithm.h`, fenv-safe tests, FP matchers, and the unit-test framework.

## Integration Points
Concrete `fminimum*` smoke tests include this header through CMake `HDRS` entries. It mirrors `FMaximumTest.h` with inverted comparison logic.

## Risks
NaN payload/signaling behavior is not deeply inspected, only result propagation. The sampled range does not cover every finite pair.

## Test/Build Signals
Passing tests show the target propagates NaNs, selects smaller finite values, handles infinities, and follows signed-zero tie rules.
