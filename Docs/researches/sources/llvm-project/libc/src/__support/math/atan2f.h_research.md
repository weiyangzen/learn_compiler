# Research: sources/llvm-project/libc/src/__support/math/atan2f.h

## Purpose
Implements the primary `math::atan2f(float y, float x)` support routine. It uses a double-precision fast path with optional float-only fallback inclusion when accurate passes are skipped.

## Important APIs/Data Structures
Exports `LIBC_INLINE float atan2f(float y, float x)` and helper `atan2f_double_double(...)` for accurate fallback. Important data includes double-double `ATAN_I[17]`, polynomial `COEFFS[9]`, split helper `split_d`, and quadrant constants in `CONST_ADJ`.

## Control Flow
The function handles NaNs, signed zeros, and infinities through explicit tables; otherwise it chooses numerator and denominator by magnitude, computes the ratio, reduces by nearest multiples of 1/16, evaluates a polynomial, and combines with quadrant constants. It first returns when the double result is safely away from a float rounding boundary, then calls `atan2f_double_double` for tighter double-double reconstruction.

## Dependencies
Depends on `inv_trigf_utils.h`, `FPBits`, `FEnvImpl`, `PolyEval`, `DoubleDouble`, `multiply_add`, `nearest_integer`, config/optimization macros, and CPU FMA feature macros. May include `atan2f_float.h` under size/skip-accurate-pass configuration.

## Integration Points
This is the float atan2 backend for libc wrappers and shares inverse-trig range-reduction constants with `atanf.h`. The accurate fallback integrates with fputil bit-casting and rounding nudges.

## Risks
The main risks are last-bit errors around the fast-path rounding mask, exceptional table coverage, and target-dependent FMA behavior. Conditional inclusion of the smaller float implementation must match build flags exactly.

## Test/Build Signals
Useful signals are float exhaustive or sampled ULP tests, signed-zero quadrant tests, NaN/Inf tests, FMA and non-FMA builds, and builds with `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`/`LIBC_MATH_HAS_INTERMEDIATE_COMP_IN_FLOAT`.
