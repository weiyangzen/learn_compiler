# Research: sources/llvm-project/libc/test/src/math/smoke/FAbsTest.h

## Purpose
This header defines reusable smoke tests for absolute-value math functions.

## Important APIs/Data Structures
- `FAbsTest<T>` derives from `FEnvSafeTest`.
- `FabsFunc` is `T (*)(T)`.
- `DECLARE_SPECIAL_CONSTANTS(T)` supplies NaN, infinities, zeros, and type metadata.
- `LIST_FABS_TESTS` generates the single `SpecialNumbers` test.

## Control Flow
`testSpecialNumbers` runs under all rounding modes through `EXPECT_FP_EQ_ALL_ROUNDING`, checking NaN propagation, both infinities returning positive infinity, both signed zeros returning positive zero, and `+/-1` returning positive one.

## Dependencies
The header depends on `FEnvSafeTest`, `FPMatcher`, `Test`, and `hdr/math_macros.h`.

## Integration Points
Concrete `fabs*` smoke tests include this helper for float, double, long double, f16, f128, and bf16 variants.

## Risks
The helper does not explicitly validate NaN payload preservation or fenv exception state. Coverage is intentionally narrow and focused on sign clearing.

## Test/Build Signals
Passing generated tests signal that each absolute-value function clears the sign bit for representative special and ordinary values without rounding-mode dependence.
