# Research: sources/llvm-project/libc/src/__support/math/exp2f.h

## Purpose
This header implements `exp2f` as single-precision 2^x using base-2 range reduction, 32-entry midpoint tables, and small-input polynomials. It targets float results while often using double intermediates to keep polynomial and table reconstruction error below float rounding requirements.

## Important APIs/Data Structures
- Exported API: `exp2f(float x)` in `LIBC_NAMESPACE_DECL::math`.
- Bit handling uses `fputil::FPBits<float>` for thresholds, signs, NaNs, infinities, and raw exception values.
- Approximation data includes Sollya-generated coefficients, midpoint tables from helper headers, and range-reduction records such as `exp_b_reduc_t` when `exp10f_utils.h` is included.
- It has inline bit-pattern checks for selected hard-to-round or exact cases.

## Control Flow
The function begins with raw-bit classification for tiny inputs, overflow and underflow thresholds, infinities, NaNs, and selected exact or exceptional values. For regular inputs it range-reduces to a high exponent plus midpoint and residual, evaluates a minimax polynomial for the residual, reconstructs the scaled result, and casts to float. `*m1*` variants preserve cancellation by forming the minus-one result around the reduced representation rather than simply subtracting from a completed exponential when that would lose precision.

## Dependencies
Includes: "exp10f_utils.h", "src/__support/FPUtil/FEnvImpl.h", "src/__support/FPUtil/FPBits.h", "src/__support/FPUtil/PolyEval.h", "src/__support/FPUtil/except_value_utils.h", "src/__support/FPUtil/multiply_add.h", "src/__support/FPUtil/nearest_integer.h", "src/__support/FPUtil/rounding_mode.h", "src/__support/common.h", "src/__support/macros/config.h", "src/__support/macros/optimization.h" // LIBC_UNLIKELY, "src/__support/macros/properties/cpu_features.h".
Observed FPUtil calls: `fputil::FPBits`, `fputil::fenv_is_round_up`, `fputil::multiply_add`, `fputil::nearest_integer`, `fputil::polyeval`, `fputil::quick_get_round`, `fputil::raise_except_if_required`, `fputil::round_result_slightly_down`, `fputil::set_errno_if_required`.
Feature notes: can omit slower accurate-pass tables or Ziv retry logic; uses target nearest-integer instruction for reduction.

## Integration Points
The header is included by the corresponding libc float math wrapper. It shares `exp10f_utils.h`, `common_constants.h`, or `exp_float_constants.h` with related exponential functions and relies on FPUtil for fenv, errno, nearest-integer, multiply-add, and polynomial evaluation.

## Risks
Boundary constants encode the public overflow/underflow contract, so off-by-one bit thresholds can change errno, exception flags, or directed-rounding results. Hard-to-round exception tables and exact-value fast paths must stay synchronized with polynomial/table errors. `*m1*` paths are particularly sensitive around zero where cancellation dominates.

## Test/Build Signals
Important tests include tiny values, exact powers, known hard-to-round bit patterns, largest finite outputs, first subnormal outputs, all rounding modes, NaNs, and infinities. Build coverage should include FMA and non-FMA configurations plus accurate-pass skipping where the file has such guards.
