# Research: sources/llvm-project/libc/src/__support/math/range_reduction_double_common.h

## Purpose
`range_reduction_double_common.h` provides shared double-precision trigonometric range-reduction data and helpers for `sin`, `cos`, `tan`, and `sincos` implementations. It contains the common tables and accurate fallback primitives used by both FMA and non-FMA large-reduction variants.

## Important APIs/Data Structures
Important definitions include `SPLIT`, `DoubleDouble`, `Float128`, `FAST_PASS_EXPONENT`, `range_reduction_small`, the `ONE_TWENTY_EIGHT_OVER_PI` table, `LargeRangeReduction`, `range_reduction_small_f128`, and `SIN_K_PI_OVER_128_F128`. `LargeRangeReduction` stores intermediate state so a fast pass can be followed by an accurate pass without recomputing all setup.

## Control Flow
For inputs below `2^16`, `range_reduction_small` computes `k = round(x * 128/pi)` and a double-double residual for `x - k*pi/128`. For larger inputs, FMA or non-FMA headers implement `LargeRangeReduction::fast`; this common header supplies the constants and the Float128 accurate path used after a failed Ziv rounding test.

## Dependencies
The header depends on double-double arithmetic, dyadic Float128 arithmetic, multiply-add, nearest-integer helpers, integer literals, common support, config, and optimization macros.

## Integration Points
`sin.h` and `sincos.h` include this file directly and then include either `range_reduction_double_fma.h` or `range_reduction_double_nofma.h`. The resulting `k` indexes `SIN_K_PI_OVER_128` tables while the residual feeds `sincos_eval.h`.

## Risks
The constants are generated to specific precision and exactness properties; changing split widths or table values can invalidate error bounds. The accurate-pass state in `LargeRangeReduction` must stay consistent across the FMA and non-FMA fast implementations.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Double trigonometric tests should cover the transition at `2^-7`, `2^16`, large finite inputs, Ziv retry cases, and both FMA and non-FMA builds.
