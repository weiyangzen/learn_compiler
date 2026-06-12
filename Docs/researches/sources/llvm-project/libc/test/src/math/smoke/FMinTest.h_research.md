# Research: sources/llvm-project/libc/test/src/math/smoke/FMinTest.h

## Purpose
`FMinTest.h` defines typed smoke tests for classic `fmin` variants. It verifies numeric fallback for quiet NaN, infinity ordering, signed-zero tie behavior, and minimum selection over sampled finite pairs.

## Important APIs/Data Structures
`FMinTest<T>` derives from `FEnvSafeTest` and defines `FMinFunc = T (*)(T, T)`. `DECLARE_SPECIAL_CONSTANTS(T)` supplies NaN, infinities, signed zeros, `FPBits`, `StorageType`, and `STORAGE_MAX`. `LIST_FMIN_TESTS` expands a concrete fixture into NaN, infinity, zero, and sampled range tests.

## Control Flow
`testNaN` checks classic `fmin` behavior where a quiet NaN paired with a number returns the number and two NaNs return NaN. `testInfArg` and `testNegInfArg` verify ordering around positive and negative infinity. `testBothZero` checks that negative zero wins mixed zero pairs. `testRange` walks paired raw storage values from low and high ends, skips inf/NaN and zero-zero pairs, and expects the smaller finite operand.

## Dependencies
The header includes `CPP/algorithm.h`, `FEnvSafeTest`, `FPMatcher`, and the unit-test framework. It uses `cpp::max` for the sampled range step and FP matcher macros for signed-zero-sensitive comparisons.

## Integration Points
Concrete `fmin*` smoke tests include this header and are registered from `CMakeLists.txt` in the smoke directory. It complements `FMaxTest.h` and differs from newer `FMinimum*` headers in NaN naming and standard semantics.

## Risks
The sampled range is not exhaustive and skips zero-zero pairs because those are handled separately. NaN payload and signaling-NaN exception behavior are not deeply inspected in this classic `fmin` template.

## Test/Build Signals
Passing generated tests should indicate correct classic `fmin` behavior for NaNs, infinities, signed zeros, and sampled finite pairs.
