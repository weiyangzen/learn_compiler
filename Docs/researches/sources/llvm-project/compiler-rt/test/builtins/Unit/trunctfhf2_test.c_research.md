# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/trunctfhf2_test.c

## Purpose
This file validates the quad-precision-to-half conversion builtin `__trunctfhf2` for configurations where `long double` is binary128 and compiler-rt has half-float support. It combines the common half-conversion edge suite with additional binary128-specific rounding and range cases.

## Important APIs/Data Structures
The tested API is `TYPE_FP16 __trunctfhf2(long double a)`. The helper `test__trunctfhf2(long double a, uint16_t expected)` compares the returned half value with `compareResultH` and prints actual/expected 16-bit encodings. `TYPE_FP16`, NaN/Inf constructors, and conversion helpers are from `fp_test.h`.

## Control Flow
Meaningful code is guarded by `__LDBL_MANT_DIG__ == 113 && defined(COMPILER_RT_HAS_FLOAT16)`. `main` checks NaNs, infinities, signed zeros, pi, overflow, exact normal and minimum normal values, denormal results, underflow to signed zero, maximum finite half, transition to infinity, and several binary128 literals with expected half encodings. Unsupported configurations print `skipped`.

## Dependencies
The file includes `int_lib.h`, `<stdio.h>`, and conditionally `fp_test.h`. It requires `%librt`, `librt_has_trunctfhf2`, binary128 `long double`, and compiler-rt half-float support. A static assertion checks that `TYPE_FP16` is 16 bits.

## Integration Points
This file bridges the quad conversion tests and half conversion tests. It reuses the exact half encoding oracle style from `truncdfhf2_test.c` and `truncsfhf2_test.c`, while depending on the binary128 feature checks used by other `trunctf*` tests.

## Risks
The active path is narrow and may skip on many targets. Half support and binary128 `long double` must agree with compiler-rt's ABI assumptions. Exact expected encodings make the test sensitive to rounding and NaN canonicalization changes.

## Test/Build Signals
Passing enabled runs exit `0`; mismatches print `error in test__trunctfhf2(...)` with actual and expected half encodings. Missing format or half support produces a successful `skipped` run.
