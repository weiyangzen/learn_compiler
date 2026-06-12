# Research: sources/llvm-project/libc/src/__support/math/tan.h

## Purpose
implements double-precision `tan` with fast double-double range reduction and an optional Float128 accurate pass for Ziv-style correct rounding.

## Important APIs/Data Structures
The public API is `math::tan(double)`. Internal APIs include `tan_internal::tan_eval(DoubleDouble&, DoubleDouble&)`, the Float128 `tan_eval`, and `newton_raphson_div` for accurate fallback division.

- Includes: `"hdr/errno_macros.h"`, `"range_reduction_double_common.h"`, `"src/__support/FPUtil/FEnvImpl.h"`, `"src/__support/FPUtil/FPBits.h"`, `"src/__support/FPUtil/PolyEval.h"`, `"src/__support/FPUtil/double_double.h"`, `"src/__support/FPUtil/dyadic_float.h"`, `"src/__support/FPUtil/except_value_utils.h"`, `"src/__support/FPUtil/multiply_add.h"`, `"src/__support/FPUtil/rounding_mode.h"`, plus additional support headers.
- Visible symbols detected in this file: `tan_eval`, `TAN_COEFFS`, `tan`.
- Feature/config gates present: `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`, `LIBC_MATH_HAS_SMALL_TABLES`.

## Control Flow
The top-level function classifies tiny, small, large, NaN, and infinity inputs; performs small or large range reduction to `k*pi/128 + y`; evaluates `tan(y)`; combines it with sine-table values for `k*pi/128`; then either returns the fast quotient or runs a Float128 accurate pass if the rounding interval is ambiguous.

## Dependencies
It depends on range-reduction headers selected by FMA capability, sine tables from the double range-reduction support, `FPBits`, fenv/errno support, double-double arithmetic, dyadic Float128, polynomial evaluation, and rounding mode helpers.

## Integration Points
This header supplies the inline implementation behind the public double `tan` entrypoint and shares range-reduction/table infrastructure with other double trigonometric functions.

## Risks
The main risks are argument reduction for very large inputs, table-index quadrant signs, denominator cancellation near poles, correct exception behavior for infinities and signaling NaNs, and divergence between the fast and accurate paths.

## Test/Build Signals
Useful test/build signals are all rounding-mode conformance tests, pole-neighborhood tests, huge-argument reduction tests, FMA and non-FMA builds, small-table builds, and NaN/infinity errno/fenv checks.
