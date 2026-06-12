# Research: sources/llvm-project/libc/src/__support/math/range_reduction.h

## Purpose
`range_reduction.h` implements the non-FMA single-precision trigonometric range-reduction helpers used by `sinf`, `cosf`, and `sincosf` style paths. It reduces a float input into `k` and fractional `y` such that the argument is represented around multiples of `pi/32`.

## Important APIs/Data Structures
The namespace `trigonometric_func_utils_internal` exposes `FAST_PASS_BOUND`, `N_ENTRIES`, `THIRTYTWO_OVER_PI_28`, `THIRTYTWO_OVER_PI_28_LSB_EXP`, `small_range_reduction`, and `large_range_reduction`. The 28-bit chunks of `32/pi` are chosen so products are exact without FMA.

## Control Flow
`small_range_reduction` multiplies by the leading `32/pi` chunk, rounds to an integer, and accumulates lower chunks with `multiply_add`. `large_range_reduction` skips chunks whose least significant product bits cannot affect `k & 63`, computes high and low integer parts, and accumulates the residual fractional part.

## Dependencies
The header depends on `FPBits`, `multiply_add`, `nearest_integer`, common support, and config macros. It does not depend on double-precision trigonometric range reduction.

## Integration Points
`sincosf_utils.h` imports these names when double FMA is unavailable. Higher-level trigonometric functions use the returned `k` to select table values and `y` for polynomial evaluation.

## Risks
Indexing assumes there are enough `32/pi` chunks after the skipped prefix; changes to `N_ENTRIES` or exponent thresholds can cause out-of-bounds access or insufficient residual precision. Exact-product assumptions depend on the 28-bit split.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Builds without `LIBC_TARGET_CPU_HAS_FMA_DOUBLE` are required to exercise this path. Tests should include very large float magnitudes where chunk skipping determines the low six quotient bits.
