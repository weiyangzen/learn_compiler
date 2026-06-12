# Research: sources/llvm-project/libc/test/src/math/smoke/FMaximumTest.h

## Purpose
`FMaximumTest.h` defines smoke tests for `fmaximum` variants, which return the greater operand but propagate NaN if either input is NaN.

## Important APIs/Data Structures
`FMaximumTest<T>` derives from `FEnvSafeTest` and defines `FMaximumFunc = T (*)(T, T)`. It uses type-specific special constants and storage metadata from `DECLARE_SPECIAL_CONSTANTS(T)`. `LIST_FMAXIMUM_TESTS` creates the fixture tests.

## Control Flow
`testNaN` expects NaN for all NaN-containing pairs. `testInfArg` and `testNegInfArg` assert ordering with infinities. `testBothZero` defines signed-zero behavior for zero ties. `testRange` samples paired raw encodings and expects the larger finite value, skipping inf/NaN and zero-zero pairs.

## Dependencies
The header includes `CPP/algorithm.h`, fenv-safe tests, FP matchers, and the unit-test framework.

## Integration Points
The smoke CMake file uses this header for `fmaximum*` targets and, in some blocks, related minimum targets appear nearby. It is part of the C maximum/minimum API tests rather than the older `fmax` API.

## Risks
NaN payload and signaling-NaN exception behavior are not deeply inspected here; this template only verifies NaN result propagation. The finite range is sampled rather than exhaustive.

## Test/Build Signals
Passing tests show the target propagates NaNs, selects greater finite values, handles infinities, and follows the specified signed-zero tie outcomes.
