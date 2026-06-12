# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/trunctfxf2_test.c

## Purpose
This file tests `__trunctfxf2`, the conversion from binary128 (`tf_float`) to x87 80-bit extended precision (`long double`) on x86_64 configurations where `long double` has a 64-bit mantissa and `__float128` is available.

## Important APIs/Data Structures
The API under test is `COMPILER_RT_ABI long double __trunctfxf2(tf_float a)`. The helper `test__trunctfxf2(tf_float a, uint64_t expectedHi, uint64_t expectedLo)` compares the result with `compareResultF80`, using a split high/low representation of the expected 80-bit value. `tf_float`, `fromRep128`, `makeQNaN128`, `makeNaN128`, and `makeInf128` come from `fp_test.h`.

## Control Flow
Active code requires `__LDBL_MANT_DIG__ == 64`, `__x86_64__`, and either `__FLOAT128__` or `__SIZEOF_FLOAT128__`. `main` checks NaNs, infinity, zero, representative finite conversions, large and small exponents, several halfway rounding scenarios, a rounding case that changes exponent, and two denormal x87 results. Unsupported configurations print `skipped`.

## Dependencies
The file includes `int_lib.h`, `<stdio.h>`, and conditionally `fp_test.h`. It depends on `%librt`, lit feature `librt_has_trunctfxf2`, x86_64 extended precision ABI, and compiler support for binary128 literals/construction.

## Integration Points
This is the x87 extended-precision destination member of the `trunctf*` conversion family. It integrates with compiler-rt's F80 comparison helpers rather than relying on host numeric equality.

## Risks
The compile-time assertion names 128-bit `long double` storage even though the semantic guard is 64 mantissa bits, reflecting x87 storage layout assumptions. The test is highly target-specific and will mostly skip outside x86_64. Rounding halfway cases are sensitive to exact representation helper correctness.

## Test/Build Signals
Enabled runs return `0` if all exact F80 representation checks pass. Failures print the input, actual `long double`, and expected value. Unsupported targets print `skipped`.
