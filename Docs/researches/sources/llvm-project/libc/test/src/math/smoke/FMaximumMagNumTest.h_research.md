# Research: sources/llvm-project/libc/test/src/math/smoke/FMaximumMagNumTest.h

## Purpose
`FMaximumMagNumTest.h` tests `fmaximum_mag_num` variants: select the operand with larger magnitude, but use numeric fallback for quiet NaN paired with a number and raise invalid for signaling NaNs.

## Important APIs/Data Structures
`FMaximumMagNumTest<T>` derives from `FEnvSafeTest` and defines `FMaximumMagNumFunc = T (*)(T, T)`. It uses `FPBits` to compare NaN bit patterns and `fputil::abs` for magnitude decisions. `LIST_FMAXIMUM_MAG_NUM_TESTS` emits the concrete test cases.

## Control Flow
`testNaN` exhaustively covers quiet NaN fallback, signaling NaN `FE_INVALID`, and NaN bit-pattern expectations when both operands are NaNs. `testInfArg`, `testNegInfArg`, and `testBothZero` set special-case expectations. `testRange` samples raw encodings and expects the operand with greater absolute value, with ties falling to the second operand in the tested branch.

## Dependencies
The header includes `CPP/algorithm.h`, `FPUtil/BasicOperations.h`, `FPBits.h`, fenv-safe tests, FP matchers, and the unit-test framework.

## Integration Points
Concrete `fmaximum_mag_num*` smoke targets include this header and are registered in CMake with the relevant libc math function. It pairs conceptually with `FMaximumMagTest.h`, which propagates NaN instead of preferring numbers.

## Risks
The sampled finite range does not exhaust all magnitude ties. The tests assert specific canonical NaN bit patterns in several cases, so implementation choices around NaN quieting are intentionally constrained.

## Test/Build Signals
Passing tests indicate correct larger-magnitude selection, quiet-NaN numeric fallback, signaling-NaN invalid exceptions, infinity handling, and signed-zero behavior.
