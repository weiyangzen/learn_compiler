# Research: sources/llvm-project/flang/lib/Evaluate/fold-real.cpp

## Purpose

This file implements real intrinsic folding. It folds host-backed math intrinsics, real model inquiries, real reductions, real conversions, complex-to-real operations, Bessel intrinsics, `NORM2`, floating-point stepping intrinsics, and real arithmetic helper intrinsics with target-aware warnings.

## Important APIs/Data Structures

- `FoldTransformationalBessel<T>()` folds transformational `BESSEL_JN` and `BESSEL_YN` over a constant integer range using host runtime wrappers.
- `Norm2Accumulator<KIND>` and `FoldNorm2<KIND>()` implement stable `NORM2` folding by reducing with a `MAXVAL(ABS(...))` scale before summing squares.
- `FoldIntrinsicFunction<Real>` is the main dispatch for real result intrinsics.
- `GetHostRuntimeWrapper()` from `fold-implementation.h` provides wrappers for one- and two-argument math functions such as trigonometric, exponential, logarithmic, gamma, error, and Bessel functions.
- Shared helpers from the other listed files provide `FoldElementalIntrinsic()`, `FoldMINorMAX()`, `RewriteSpecificMINorMAX()`, `FoldDotProduct()`, `FoldMatmul()`, `FoldMaxvalMinval()`, `FoldProduct()`, `FoldSum()`, and `ToReal()`.

## Control Flow

When the generic folder dispatches a real function reference, this file selects behavior by intrinsic name. Host-backed elemental functions are folded only when a suitable wrapper exists; otherwise, a folding-failure warning is emitted and the call remains. Elemental arithmetic helpers apply scalar methods through `FoldElementalIntrinsic()` and check `RealFlag` results for overflow, divide by zero, invalid argument, or value-check diagnostics.

Reductions use `fold-reduction.h`: `MAXVAL`, `MINVAL`, `PRODUCT`, and `SUM` dispatch to generic reduction helpers, while `NORM2` first computes a scale with a max-absolute reduction and then performs a second reduction with `Norm2Accumulator`. Conversions use `ToReal()` for `REAL` and `DBLE`, and `DPROD` rewrites to double-precision multiplication before folding.

## Dependencies

This file includes `fold-implementation.h`, `fold-matmul.h`, and `fold-reduction.h`. It depends on scalar real and complex methods, target rounding mode, host runtime wrapper availability, reduction infrastructure, diagnostics, and type conversion utilities.

## Integration Points

The real `FoldIntrinsicFunction()` specialization is declared in `fold-implementation.h` and called by generic function-reference folding. `FoldNorm2()` uses `MaxvalMinvalAccumulator` and `DoReduction()` from `fold-reduction.h`. `MATMUL` and `DOT_PRODUCT` use the listed shared headers. The file also relies on `ToReal()` defined in `fold-implementation.h` for conversion folding.

## Risks

Host-backed math folding can be unavailable or can differ subtly from target runtime behavior, so warnings and fallback behavior are important. `NORM2` is numerically sensitive and must avoid overflow without masking true overflow. Real flag warnings must match the operation name and target rounding/subnormal behavior. Intrinsics such as `NEAREST`, `SQRT`, and IEEE next functions have edge cases around zero, NaN, invalid arguments, and unordered comparisons. `BESSEL_JN/YN` range folding depends on converting integer arguments to kind 4 and may surface conversion diagnostics.

## Test/Build Signals

Tests should cover host-folded math functions, missing-wrapper fallback diagnostics where applicable, `ABS` on complex overflow, `AINT`/`ANINT`, `DIM`, `DPROD`, `HYPOT`, `MAXVAL`/`MINVAL`, `MOD`/`MODULO` by zero, `NEAREST` invalid `S`, `NORM2`, `SCALE`, `SET_EXPONENT`, `SQRT` invalid arguments, `SUM`/`PRODUCT`, `TINY`/`HUGE`/`EPSILON`, and IEEE next intrinsics. Build signals include successful instantiation of `ExpressionBase<SomeReal>` for all supported real kinds.
