# Research: sources/gcc/libquadmath/math/sqrtq.c

## Purpose
This file implements quad-precision square root, `sqrtq`, with a layered strategy: use a soft-fp backend when available, otherwise seed Newton refinement from the best native floating type available and fall back to exponent scaling for extreme ranges.

## Important APIs/Data Structures
- `__float128 sqrtq (const __float128 x)`: exported API.
- Conditional backend:
  - `USE_SOFT_FP`
  - `FP_DECL_Q`, `FP_SQRT_Q`, `FP_PACK_Q`, exception macros from libgcc soft-fp.
- Fallback helpers:
  - `sqrt`
  - `sqrtl`
  - `frexpq`
  - `scalbnq`
- Thresholds from `<float.h>`: `DBL_MAX`, `DBL_MIN`, `LDBL_MAX`, `LDBL_MIN`.

## Control Flow
1. Handle NaN, positive infinity, zero, and negative inputs up front.
2. If `USE_SOFT_FP` is enabled, unpack the quad value, run the soft-fp sqrt operation under the current rounding mode, pack the result, and propagate exceptions.
3. Otherwise use the numeric fallback:
   - if the value fits in `double`, compute `sqrt((double)x)` as the seed and do two Newton steps;
   - else if `HAVE_SQRTL` and the value fits in `long double`, seed from `sqrtl` and do one Newton step;
   - else normalize with `frexpq`, correct odd exponents, seed using hardware `sqrt` on the mantissa, rescale with `scalbnq`, and do two Newton steps.

## Dependencies
- `quadmath-imp.h`
- `<math.h>`, `<float.h>`
- Optional `../../libgcc/soft-fp/soft-fp.h` and `quad.h`
- quadmath classification helpers such as `isnanq`, `isinfq`

## Integration Points
- This function bridges libquadmath with either libgcc soft-fp internals or host C-library sqrt facilities.
- The Newton fallback depends on accurate division in `__float128`, so it exercises the wider quadmath arithmetic support even without soft-fp.
- Architecture conditionals for PPC show that the file is part of the portability layer for IEEE-128 support.

## Risks
- Backend selection is heavily preprocessor-driven; platform config drift could silently switch algorithms.
- Newton refinement count is tuned to the seed quality from `double` or `long double`; changing seeds or iteration counts can affect correct rounding.
- Negative input handling uses `(x - x) / (x - x)` specifically to raise invalid; replacing it with a plain NaN constant would change exception behavior.

## Test/Build Signals
- Build signal: different configurations should be exercised with and without `USE_SOFT_FP` and with or without `HAVE_SQRTL`.
- Functional signal: tests should cover zero, subnormals, normal values across exponent ranges, negative inputs, NaNs, and positive infinity.
- Accuracy signal: compare fallback results against a known-good reference near perfect squares and near range edges.
