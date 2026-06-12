# Research: sources/llvm-project/libc/test/src/math/smoke/FMinimumMagTest.h

## Purpose
`FMinimumMagTest.h` defines smoke tests for `fminimum_mag` variants, which select the operand with smaller absolute value while propagating NaN.

## Important APIs/Data Structures
`FMinimumMagTest<T>` derives from `FEnvSafeTest` and defines `FMinimumMagFunc = T (*)(T, T)`. It uses `fputil::abs` for magnitude comparison and special constants from the FP matcher infrastructure. `LIST_FMINIMUM_MAG_TESTS` generates the concrete test cases.

## Control Flow
`testNaN` expects NaN for any NaN-containing pair. `testInfArg` and `testNegInfArg` ensure infinities lose to finite magnitudes and compare correctly against each other. `testBothZero` defines signed-zero tie behavior. `testRange` samples finite raw encodings and expects the operand with smaller absolute value.

## Dependencies
The header includes `CPP/algorithm.h`, `FPUtil/BasicOperations.h`, fenv-safe tests, FP matchers, and the unit-test framework.

## Integration Points
It is used by concrete `fminimum_mag*` smoke tests registered in the smoke CMake file. It mirrors `FMaximumMagTest.h` with inverted magnitude comparison.

## Risks
Magnitude ties are only partly covered, mostly by signed-zero tests. NaN signaling details are not as explicit as in `_num` variants.

## Test/Build Signals
Passing generated tests confirm NaN propagation, smaller-magnitude selection, infinity behavior, and signed-zero tie semantics for the target function.
