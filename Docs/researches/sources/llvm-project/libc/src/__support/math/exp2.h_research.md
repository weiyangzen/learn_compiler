# Research: sources/llvm-project/libc/src/__support/math/exp2.h

## Purpose
This header provides the inline double-precision implementation for `exp2`. `math::exp2(double)` computes 2^x with base-2 range reduction, `EXP2_MID1/EXP2_MID2`, denormal Ziv tests, and accurate-pass fallbacks. It is the high-accuracy support body used by libc wrappers rather than a declaration-only header.

## Important APIs/Data Structures
- Exported API: `exp2(double x)` in `LIBC_NAMESPACE_DECL::math`.
- Internal helpers include polynomial evaluators, accurate-pass functions such as `exp2_double_double`/`exp2_f128` where present, `set_exceptional` handling, and `exp2_denorm`.
- Key data structures: `fputil::FPBits<double>`, `fputil::DoubleDouble`, `fputil::DyadicFloat<128>`, and `fputil::TripleDouble` lookup entries from `exp_constants.h`.
- Constants and tables: range-reduction constants, error bounds, Sollya-generated polynomial coefficients, and `EXP2_MID1`/`EXP2_MID2` table entries.

## Control Flow
The public function first inspects raw bits to catch tiny inputs, overflow/underflow thresholds, infinities, and NaNs with correct errno/fenv behavior. For normal inputs it performs range reduction to choose high exponent and table indices, evaluates a low-order polynomial for the residual, multiplies table components with the polynomial result, and applies Ziv-style interval checks. When the fast double path is inconclusive and accurate passes are enabled, it recomputes the residual in double-double and then 128-bit dyadic precision before converting back to double. The file has a dedicated denormal path using `ziv_test_denorm`.

## Dependencies
Includes: "common_constants.h" // Lookup tables EXP2_MID1 and EXP_M2., "exp_constants.h", "exp_utils.h" // ziv_test_denorm., "src/__support/CPP/bit.h", "src/__support/CPP/optional.h", "src/__support/FPUtil/FEnvImpl.h", "src/__support/FPUtil/FPBits.h", "src/__support/FPUtil/PolyEval.h", "src/__support/FPUtil/double_double.h", "src/__support/FPUtil/dyadic_float.h", "src/__support/FPUtil/multiply_add.h", "src/__support/FPUtil/nearest_integer.h", "src/__support/FPUtil/rounding_mode.h", "src/__support/FPUtil/triple_double.h", "src/__support/common.h", "src/__support/integer_literals.h", "src/__support/macros/config.h", "src/__support/macros/optimization.h" // LIBC_UNLIKELY.
Observed FPUtil calls: `fputil::DoubleDouble`, `fputil::DyadicFloat`, `fputil::FPBits`, `fputil::TripleDouble`, `fputil::multiply_add`, `fputil::polyeval`, `fputil::quick_add`, `fputil::quick_get_round`, `fputil::quick_mul`, `fputil::quick_mult`, `fputil::raise_except_if_required`, `fputil::set_errno_if_required`.
Feature notes: can omit slower accurate-pass tables or Ziv retry logic; has double-FMA-specific error bounds or paths.

## Integration Points
This file integrates with `exp_constants.h` for double table data and `exp_utils.h` for denormal Ziv tests. It is consumed by libc `exp`, `exp2`, or `exp10` entry points and shares rounding/exception services with `FEnvImpl`, `rounding_mode`, and `FPBits`.

## Risks
Correctness is sensitive to hexadecimal constants, table indexing, and exponent reconstruction. Small changes can break correctly rounded boundary cases, especially near subnormal outputs, overflow thresholds, and active non-nearest rounding modes. Accurate-pass skipping reduces cost but increases dependence on the fast-path error bounds being conservative.

## Test/Build Signals
Tests should include exhaustive or high-density checks around zero, table boundaries, denormal thresholds, overflow thresholds, infinities, NaNs, and all four rounding modes. Build signals should cover configurations with and without `LIBC_MATH_HAS_SKIP_ACCURATE_PASS` and target FMA/nearest-integer features where relevant.
