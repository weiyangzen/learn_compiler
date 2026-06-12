# Research: sources/llvm-project/libc/src/__support/math/tanhf.h

## Purpose
implements single-precision hyperbolic tangent using Taylor approximations for small inputs, saturation for large inputs, and an exp-based reduction for the middle range.

## Important APIs/Data Structures
`math::tanhf(float)` is the exported inline implementation. It uses constants from `ExpBase`, `FPBits<float>`, polynomial evaluation, nearest-integer helpers, and rounding-result helpers.

- Includes: `"exp10f_utils.h"`, `"src/__support/FPUtil/FPBits.h"`, `"src/__support/FPUtil/PolyEval.h"`, `"src/__support/FPUtil/except_value_utils.h"`, `"src/__support/FPUtil/multiply_add.h"`, `"src/__support/FPUtil/nearest_integer.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/optimization.h"`, `"src/__support/macros/properties/cpu_features.h"`.
- Visible symbols detected in this file: `tanhf`, `LOG2_E_EXP2_6`, `COEFFS`.

## Control Flow
The function splits inputs into small, large/special, and middle ranges. Small inputs use a cubic or Taylor polynomial; large finite inputs round slightly toward `+/-1`; NaN and infinity are handled separately; middle inputs reduce `e^(2x)` via base-2 tables and return `(r - mh) / (r + mh)`.

## Dependencies
It depends on `exp10f_utils.h` for exponential tables/constants, `FPBits`, exception helpers, polynomial evaluation, multiply-add, nearest-integer support, and CPU nearest-int feature macros.

## Integration Points
This header is the float `tanh` backend and shares exp table infrastructure with other scalar exponential-family functions.

## Risks
Risks include saturation thresholds, directed rounding around `+/-1`, NaN signaling behavior, and consistency between nearest-integer and fallback range-reduction code paths.

## Test/Build Signals
Test signals include special values, tiny cubic behavior, thresholds around `|x| = 15`, all rounding modes near saturation, and builds with/without hardware nearest-int support.
