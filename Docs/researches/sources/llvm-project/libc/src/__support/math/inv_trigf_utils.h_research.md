# Research: sources/llvm-project/libc/src/__support/math/inv_trigf_utils.h

## Purpose
`sources/llvm-project/libc/src/__support/math/inv_trigf_utils.h` is a utility header for single-precision inverse trigonometric functions. It provides shared constants, lookup tables, and polynomial evaluators used by atanf/atan2f/asinf/asinpif-style implementations, keeping the expensive approximation data in one internal namespace.

## Important APIs/Data Structures
- Namespace: `LIBC_NAMESPACE_DECL::inv_trigf_utils_internal`.
- Constants: `M_MATH_PI`, `M_MATH_PI_2`, `ATAN_COEFFS[17][9]`, `ATAN_K_OVER_16[17]`, `ASIN_COEFFS[12]`, and `ASINPI_COEFFS[13]`.
- Exported inline helpers: `atan_eval(double x, unsigned i)`, `atan_eval_no_table(double num, double den, double k_over_16)`, `asin_eval(double xsq)`, and `asinpi_eval(double v2)`.
- Uses `fputil::multiply_add` and `fputil::polyeval` to express polynomial evaluation with FMA-friendly structure.

## Control Flow
`atan_eval` evaluates a degree-8 polynomial selected by a table index for a reduced input near `i/16`, using grouped powers to reduce dependency depth. `atan_eval_no_table` forms a reduced quotient from numerator/denominator and a `k/16` anchor, then evaluates an odd Taylor polynomial through the ninth-degree term. `asin_eval` evaluates the tail of an even polynomial approximation to `asin(x)/x` from `xsq`. `asinpi_eval` evaluates the tail of an even polynomial for `asin(x)/(pi*x)` using an Estrin scheme over `v2`, `v4`, `v8`, and `v16` for instruction-level parallelism.

## Dependencies
The header depends on `src/__support/FPUtil/PolyEval.h`, `src/__support/FPUtil/multiply_add.h`, `src/__support/common.h`, and `src/__support/macros/config.h`. Its coefficients are embedded directly in this header, with comments documenting Sollya generation commands and expected approximation error bounds.

## Integration Points
This file is a shared internal dependency for LLVM libc single-precision inverse trig entry points. Callers perform argument reduction and special-case handling, then use these helpers for the polynomial core. The table organization by sixteenth intervals supports atanf and atan2f fast paths, while the asin/asinpi helpers support functions that need consistent polynomial tails.

## Risks
The constants are dense generated data, so transcription or formatting mistakes can silently affect accuracy. Index bounds for `ATAN_COEFFS` and `ATAN_K_OVER_16` must be enforced by callers because the helpers assume valid reduced ranges and table indices. FMA contraction and polynomial grouping influence final error; changing helper dependencies or compiler flags can alter rounding behavior.

## Test/Build Signals
Build signals are successful inclusion by inverse-trig implementations and availability of FPUtil polynomial/multiply-add helpers. Numeric tests should validate caller functions over reduced intervals, table boundaries at multiples of `1/16`, very small inputs, and asin/asinpi ranges up to `0.5`. Regeneration checks should compare coefficients against the documented Sollya scripts or known reference results.
