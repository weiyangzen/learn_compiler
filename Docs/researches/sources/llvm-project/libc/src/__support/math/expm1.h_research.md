# Research: sources/llvm-project/libc/src/__support/math/expm1.h

## Purpose
This header implements `expm1(double)`, computing e^x - 1 with cancellation-aware high-accuracy logic. It parallels the double `exp` implementation but reconstructs the result around the `-1` term so small inputs and negative ranges retain precision.

## Important APIs/Data Structures
- Exported API: `expm1(double x)` in `LIBC_NAMESPACE_DECL::math`.
- Internal helpers include `poly_approx_d`, `poly_approx_dd`, `poly_approx_f128`, `expm1_f128`, `exp_double_double`, and `set_exceptional`.
- Data structures include `fputil::FPBits<double>`, `DoubleDouble`, `DyadicFloat<128>`, `TripleDouble`, and common exponential tables.
- Error bounds are encoded as bit-level constants for fast Ziv-style decisions.

## Control Flow
The function classifies tiny, overflow, underflow, infinity, and NaN cases first. Normal inputs are reduced using log2(e) and split log(2) constants, table factors are read from midpoint arrays, and the residual is evaluated with a polynomial approximating `(exp(dx)-1)/dx`. The reconstruction combines the table factor minus one with the residual contribution. If the fast path cannot prove the rounded result, double-double and 128-bit dyadic fallbacks recompute the residual and final value.

## Dependencies
Includes: "common_constants.h" // Lookup tables EXP_M1 and EXP_M2., "exp_constants.h", "src/__support/CPP/bit.h", "src/__support/FPUtil/FEnvImpl.h", "src/__support/FPUtil/FPBits.h", "src/__support/FPUtil/PolyEval.h", "src/__support/FPUtil/double_double.h", "src/__support/FPUtil/dyadic_float.h", "src/__support/FPUtil/except_value_utils.h", "src/__support/FPUtil/multiply_add.h", "src/__support/FPUtil/rounding_mode.h", "src/__support/FPUtil/triple_double.h", "src/__support/common.h", "src/__support/integer_literals.h", "src/__support/macros/config.h", "src/__support/macros/optimization.h" // LIBC_UNLIKELY.
Observed FPUtil calls: `fputil::DoubleDouble`, `fputil::DyadicFloat`, `fputil::FPBits`, `fputil::TripleDouble`, `fputil::exact_add`, `fputil::multiply_add`, `fputil::polyeval`, `fputil::quick_add`, `fputil::quick_get_round`, `fputil::quick_mul`, `fputil::quick_mult`, `fputil::raise_except_if_required`, `fputil::round_result_slightly_up`, `fputil::set_errno_if_required`.
Feature notes: accurate-pass macros and debug-only printing are the notable compile-time controls.

## Integration Points
`expm1.h` is the support implementation for libc `expm1`. It shares tables with `exp.h` and `exp2.h`, and shares fenv/errno behavior with the rest of libc math through FPUtil.

## Risks
The algorithm is most fragile near zero and around negative values where e^x is close to one or subnormal. Table constants, split-log constants, and exception thresholds must be kept in sync with the Ziv error bounds. Skipping accurate passes makes the fast path's conservatism especially important.

## Test/Build Signals
Tests should emphasize tiny signed values, cancellation intervals, values near log(2^-54), overflow thresholds, directed rounding, NaNs, infinities, and hard-to-round cases. Build coverage should include accurate-pass and skip-accurate-pass configurations.
