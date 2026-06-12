# Research: sources/llvm-project/libc/src/__support/math/sincos.h

## Purpose
`sincos.h` implements `math::sincos(double x, double *sin_x, double *cos_x)`, computing sine and cosine together so range reduction and polynomial work are shared.

## Important APIs/Data Structures
The public API writes through two pointers. Internally it uses the same `DoubleDouble`, `Float128`, `LargeRangeReduction`, and `SIN_K_PI_OVER_128` data as `sin.h`, plus `sincos_eval` to compute both local sine and cosine of the reduced residual.

## Control Flow
The function classifies small, normal, large, infinity, and NaN inputs. It performs range reduction to `k*pi/128 + y`, evaluates `sin(y)` and `cos(y)`, looks up sine and cosine of the multiple, and combines them with angle-addition formulas to produce both outputs. Non-skip-accurate builds perform interval checks and can recompute with Float128 when either result is not conclusively rounded.

## Dependencies
Dependencies include errno macros, double range reduction, `sincos_eval.h`, FP environment support, `FPBits`, double-double and dyadic-float utilities, exception-value helpers, multiply-add, rounding-mode helpers, config, optimization, and CPU feature macros.

## Integration Points
This is the paired-output sibling of `sin.h` and likely shares core behavior with double `cos` implementations outside the listed set. It selected FMA or non-FMA reduction headers and table-size variants at compile time.

## Risks
Because two results share one reduction, a bug in quotient or residual computation affects both outputs. Pointer outputs are assumed valid. Correct rounding must consider both sine and cosine intervals before skipping accurate recomputation.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Tests should verify both outputs simultaneously, including signed zero behavior for sine, cosine near one, large inputs, NaNs/infinities, exceptional rounding cases, and all macro-selected reduction paths.
