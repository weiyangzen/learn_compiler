# Research: sources/llvm-project/libc/test/src/math/smoke/DivTest.h

## Purpose
This header defines reusable smoke tests for floating-point division variants with separate output and input types.

## Important APIs/Data Structures
- `DivTest<OutType, InType>` derives from `FEnvSafeTest`.
- `DivFunc` is `OutType (*)(InType, InType)`.
- Type-specific constants are provided for both output and input types through `DECLARE_SPECIAL_CONSTANTS`.
- `LIST_DIV_TESTS` expands the helper into concrete `TEST_F` cases.

## Control Flow
The helper checks NaN and infinity behavior, division by signed zero, invalid `0/0` and `inf/inf` operations, overflow/underflow range errors under each rounding mode, and an inexact `1/3` result. Rounding-mode cases use `ForceRoundingMode` guards and assert both result and exception/errno behavior.

## Dependencies
It includes errno and fenv macros, `FEnvSafeTest`, `FPMatcher`, `RoundingModeUtils`, and `Test`. It relies on `FE_DIVBYZERO`, `FE_INVALID`, `FE_OVERFLOW`, `FE_UNDERFLOW`, `FE_INEXACT`, `EDOM`, and `ERANGE`.

## Integration Points
Concrete smoke tests for `fdiv`, `f16div`, `bf16div`, and related variants include this header to share IEEE division behavior coverage.

## Risks
Expected overflow and underflow results depend heavily on rounding mode and conversion width. The final division-by-zero block appears to repeat `func(1.0, +0)` where a negative numerator or different sign case may have been intended. Any errno policy change will affect many generated tests.

## Test/Build Signals
Passing generated tests signal correct division special cases, invalid-operation handling, divide-by-zero signaling, range-error behavior across rounding modes, and inexact exception raising.
