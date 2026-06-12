# Research: sources/llvm-project/libc/test/src/math/smoke/FMaximumMagTest.h

## Purpose
`FMaximumMagTest.h` defines smoke tests for `fmaximum_mag` variants, which select the argument with greater absolute value while propagating NaN whenever either operand is NaN.

## Important APIs/Data Structures
`FMaximumMagTest<T>` derives from `FEnvSafeTest` and defines `FMaximumMagFunc = T (*)(T, T)`. It uses `DECLARE_SPECIAL_CONSTANTS(T)` and `LIBC_NAMESPACE::fputil::abs` from `BasicOperations.h`. `LIST_FMAXIMUM_MAG_TESTS` expands the reusable checks.

## Control Flow
`testNaN` expects NaN for every operand pair involving NaN. `testInfArg` and `testNegInfArg` verify infinite magnitudes, preserving the selected operand sign. `testBothZero` checks signed-zero ties. `testRange` samples finite raw encodings and expects the operand with larger absolute value, falling to the second operand when the first is not strictly larger.

## Dependencies
The header includes `CPP/algorithm.h`, `FPUtil/BasicOperations.h`, fenv-safe tests, FP matchers, and the unit-test framework.

## Integration Points
Concrete `fmaximum_mag*` tests include this header and are wired by the smoke CMake file. It is part of the newer C maximum/minimum family and differs from `FMaxTest.h` by using magnitude and NaN propagation rules.

## Risks
Magnitude ties beyond zero are not explicitly characterized; the sampled branch selects the second operand when magnitudes compare equal. NaN payload and signaling exception details are not as exhaustive as in the `_num` variant.

## Test/Build Signals
Passing generated tests confirm NaN propagation, larger-magnitude selection, infinity behavior, and signed-zero tie expectations for the target function.
