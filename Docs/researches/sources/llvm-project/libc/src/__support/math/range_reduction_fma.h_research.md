# Research: sources/llvm-project/libc/src/__support/math/range_reduction_fma.h

## Purpose
`range_reduction_fma.h` implements the FMA-enabled single-precision trigonometric range-reduction helpers. It uses double-precision `fma` and wider chunks of `32/pi` for faster and more accurate residual computation.

## Important APIs/Data Structures
The namespace `trigonometric_fma_utils_internal` exposes `FAST_PASS_BOUND`, the five-entry `THIRTYTWO_OVER_PI` table, `small_range_reduction`, and `large_range_reduction`. The table stores double-precision digits of `32/pi` rather than 28-bit chunks.

## Control Flow
The small path rounds `x * 32/pi` and uses FMA to subtract the integer exactly enough for the polynomial residual. The large path branches by input exponent, masks off product bits that cannot affect the low quotient bits, recovers a low integer contribution, and then accumulates residual terms with chained FMA calls.

## Dependencies
The header depends on `FMA.h`, `FPBits`, `nearest_integer`, and config macros.

## Integration Points
`sincosf_utils.h` selects this namespace when `LIBC_TARGET_CPU_HAS_FMA_DOUBLE` is defined. The higher-level `sinf` and `sincosf` paths use its `FAST_PASS_BOUND` and reduction functions through namespace aliases.

## Risks
The exponent thresholds around `2^45`, `2^55`, `2^99`, and `2^110` are correctness-critical because they decide which product bits are retained. Masking product bits is delicate and tied to IEEE double layout.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. FMA-enabled builds must test small and large ranges on both sides of the documented exponent thresholds, with comparisons against high-precision references for quotient quadrant and residual accuracy.
