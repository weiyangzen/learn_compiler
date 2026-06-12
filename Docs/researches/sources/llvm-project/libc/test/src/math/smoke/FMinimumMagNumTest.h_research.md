# Research: sources/llvm-project/libc/test/src/math/smoke/FMinimumMagNumTest.h

## Purpose
`FMinimumMagNumTest.h` tests `fminimum_mag_num` variants: choose the operand with smaller magnitude, prefer a number over a quiet NaN, and raise invalid for signaling NaNs.

## Important APIs/Data Structures
`FMinimumMagNumTest<T>` derives from `FEnvSafeTest` and defines `FMinimumMagNumFunc = T (*)(T, T)`. It uses `FPBits` for NaN bit-pattern checks and `fputil::abs` for magnitude comparison. `LIST_FMINIMUM_MAG_NUM_TESTS` emits the concrete tests.

## Control Flow
`testNaN` checks quiet-NaN fallback, signaling-NaN invalid exceptions, and exact NaN bit patterns when both operands are NaNs or signaling cases dominate. `testInfArg`, `testNegInfArg`, and `testBothZero` verify special ordering and signed-zero expectations. `testRange` samples finite pairs and expects the operand with smaller magnitude, using the opposite branch structure from the maximum-magnitude version.

## Dependencies
The header includes `CPP/algorithm.h`, `FPUtil/BasicOperations.h`, `FPBits.h`, fenv-safe tests, FP matchers, and the unit-test framework.

## Integration Points
Concrete `fminimum_mag_num*` smoke tests include this template via CMake. It is the numeric-fallback counterpart to `FMinimumMagTest.h`.

## Risks
Exact NaN representation checks can constrain implementation choices. The sampled range does not exhaust every finite pair or magnitude tie case.

## Test/Build Signals
Passing tests indicate correct smaller-magnitude selection, quiet-NaN numeric fallback, signaling-NaN exception behavior, infinity handling, and signed-zero semantics.
