# Research: sources/llvm-project/libc/test/src/math/smoke/FloorTest.h

## Purpose
This header defines reusable smoke tests for `floor` variants over a templated floating-point type.

## Important APIs/Data Structures
- `FloorTest<T>` derives from `FEnvSafeTest`.
- `FloorFunc` is `T (*)(T)`.
- `DECLARE_SPECIAL_CONSTANTS(T)` supplies zeros, infinities, NaN, and type metadata.
- `LIST_FLOOR_TESTS` emits special-value, rounded-number, and fractional tests.

## Control Flow
`testSpecialNumbers` verifies zeros, infinities, and NaN. `testRoundedNumbers` confirms integral inputs are unchanged. `testFractions` checks representative positive and negative fractional values, including transitions across integer boundaries and negative values that floor away from zero.

## Dependencies
It includes `FEnvSafeTest`, `FPMatcher`, `Test`, and `hdr/math_macros.h`.

## Integration Points
Concrete `floor*` smoke tests include this helper for float, double, long double, and other supported FP formats.

## Risks
The generated test name `RoundedNubmers` is misspelled but part of the macro output. The test set is representative and does not explicitly inspect exception flags or errno.

## Test/Build Signals
Passing generated tests indicate correct floor behavior for special values, integer inputs, and common positive/negative fractional cases.
