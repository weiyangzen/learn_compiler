# Research: sources/llvm-project/libc/src/__support/math/asinhf16.h

## Purpose
`asinhf16.h` implements inline `math::asinhf16(float16)` for platforms with float16 support. It computes half-precision inverse hyperbolic sine using float arithmetic.

## Important APIs/Data Structures
The public API is `LIBC_INLINE constexpr float16 asinhf16(float16 x)`. Accurate mode defines an `ExceptValues<float16, 8>` table covering positive and negative hard cases. It uses `FPBits<float16>`, `acoshf_internal::log_eval`, `quick_get_round`, `polyeval`, `multiply_add`, `sqrt`, and casts.

## Control Flow
NaNs and infinities are handled first; signaling NaNs raise invalid and all other infinities/quiet NaNs return `x`. In accurate mode, exception-table entries return preadjusted values. For `|x| <= 0.25`, very small values return `x` with rounding-mode-specific ULP adjustments, and the rest use a polynomial for `x * P(x^2)`. Larger inputs compute `sign(x) * log(|x| + sqrt(x^2 + 1))` by using `multiply_add(xf, x_sign, sqrt_term)` before `log_eval`.

## Dependencies
It is guarded by the float16 macro and depends on `acoshf_utils.h`, FP environment and rounding-mode support, `FPBits`, polynomial evaluation, cast, exception-value utilities, multiply-add, sqrt, config, and optimization macros.

## Integration Points
The CMake target is `asinhf16`. It reuses the same logarithm helper as `acoshf16`, `acoshf`, and `asinhf`.

## Risks
The formula for the general path relies on combining sign and magnitude correctly before `log_eval`; accidental negative log arguments would be serious. The tiny-input rounding adjustments intentionally differ for upward, downward, and toward-zero modes. Exception-table entries should be preserved unless regenerated.

## Test/Build Signals
Signals include exhaustive half tests, rounding-mode tests below `0x1.718p-5`, exception-table entries, positive/negative symmetry, infinities, signaling NaNs, and builds with float16 plus accurate-pass toggles.
