# Research: sources/llvm-project/libc/src/__support/math/log10f.h

## Purpose
`sources/llvm-project/libc/src/__support/math/log10f.h` implements single-precision `math::log10f(float x)`. It uses compact lookup tables and a double-precision polynomial core to produce a float result, with explicit exact/exceptional cases for common powers and problematic inputs.

## Important APIs/Data Structures
- Exported API: `LIBC_INLINE float log10f(float x)`.
- Local constants include `LOG10_2`, a `LOG10_R[128]` table, reciprocal/range-reduction table data, and polynomial `COEFFS`.
- Uses `fputil::FPBits<float>`, `fputil::multiply_add`, `fputil::polyeval`, and `fputil::round_result_slightly_up/down` for exception values.
- Uses `fputil::set_errno_if_required` and `fputil::raise_except_if_required` for zero and negative inputs.

## Control Flow
The function first checks bit patterns with low mantissa bits clear, returning exact integers for powers of ten and a small set of pre-rounded exceptional values. It then handles zero, negative finite inputs, infinities, NaNs, and subnormals. Positive finite values are normalized into exponent `m`, table index, and mantissa; a two-step range reduction computes a small variable `v`. A polynomial in `v` plus table correction and `m * log10(2)` is evaluated in double and cast to float.

## Dependencies
The header depends on `common_constants.h`, FPUtil environment/FMA/bit/polynomial/exception-value/multiply-add helpers, common macros, and optimization macros. The algorithm stores its single-precision tables locally rather than delegating to the double `log10` implementation.

## Integration Points
This file is the LLVM libc implementation surface for float `log10f`. It integrates with FPUtil exception utilities for known hard cases and with libc namespace/config macros. Its table constants are shared conceptually with logarithm range-reduction code but are embedded in the header for the float path.

## Risks
The switch table for exact and exceptional values is sensitive to raw float bit patterns. The table index extraction and subnormal normalization must match the constants' layout. Since results are cast from double to float, tests need to catch one-ulp errors around table boundaries and exceptional rounded cases.

## Test/Build Signals
Tests should cover powers of ten, switch-listed exception values, zeros, negatives, subnormals, infinities, NaNs, and dense samples around range-reduction boundaries. Build signals include availability of FPUtil exception-value and multiply-add helpers.
