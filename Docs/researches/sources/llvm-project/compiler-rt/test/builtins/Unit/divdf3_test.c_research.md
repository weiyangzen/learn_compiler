# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/divdf3_test.c

## Purpose
This unit test checks compiler-rt's double-precision division helper `__divdf3` against exact expected IEEE-754 result encodings.

## Important APIs/Data Structures
It declares `COMPILER_RT_ABI double __divdf3(double a, double b)`. `test__divdf3()` calls the helper and compares the result using `compareResultD()` from `fp_test.h`; expected values are raw `uint64_t` encodings. Helper constructors such as `makeQNaN64()`, `makeNaN64()`, and `makeInf64()` produce special operands.

## Control Flow
`main()` tests NaN propagation, infinities, zero divisions, signed zero denominators, `1/3`, normal-to-subnormal boundaries, divisor-near-one behavior, fuzz-derived cases, and a rounding edge case for `1 / (1 - eps(0.5))`. The first mismatch exits `1`.

## Dependencies
Dependencies are `int_lib.h`, `<stdio.h>`, `fp_test.h`, fixed-width integer macros, and lit feature `librt_has_divdf3`.

## Integration Points
The test links `%librt` and validates the ABI helper used for software double division. It relies on compiler-rt's floating test utilities for exact representation comparison.

## Risks
Returned NaNs are assumed to canonicalize to a quiet NaN representation. The test is exact-bit oriented, so target-specific differences in NaN payload/sign behavior would fail even if numerically unordered. Coverage is curated rather than exhaustive.

## Test/Build Signals
Passing run exits `0`. Failures print the input operands, computed value, and expected value converted from the raw representation.
