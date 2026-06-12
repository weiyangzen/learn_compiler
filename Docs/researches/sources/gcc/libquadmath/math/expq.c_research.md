# Research: sources/gcc/libquadmath/math/expq.c

## Purpose
Implements quad-precision exponential `expq` using table-driven argument reduction, split constants, and a short polynomial intended to be nearly correctly rounded.

## Important APIs/Data Structures
- Public API: `__float128 expq(__float128 x)`.
- Supporting table header: `expq_table.h` and `__expq_table` indexing macros.
- Representation helpers: `ieee854_float128` exponent manipulation.
- Fenv usage: `feholdexcept`, `fesetround`, `fesetenv`.
- Constants array `C[]` containing overflow/underflow marks, `1/ln2`, split `ln2`, scaling constants, and polynomial coefficients `P1..P6`.

## Control Flow
For normal-range inputs the function switches temporarily to round-to-nearest, computes integer `n ≈ x/ln2`, subtracts split `ln2` pieces, then peels off two finer table indices `tval1` and `tval2` corresponding to coarse and fine exponential tables. It multiplies the precomputed table results, folds the remaining tiny reduced argument into a short polynomial for `e^x - 1`, restores the original fenv, and finally applies the remaining power-of-two scaling, with an `unsafe` branch for large exponents. Inputs outside the normal range return zero on `-inf`, underflow via `TINY*TINY`, or overflow/NaN via multiplication by a huge constant.

## Dependencies
Depends on `quadmath-imp.h`, `expq_table.h`, fenv support, and exact-enough IEEE-128 exponent manipulation.

## Integration Points
This is a central primitive used directly or indirectly by `exp2q`, `expm1q`, `cexpq`, `ccoshq`, `csinhq`, and many other higher-level functions. The companion `expq_table.h` is part of its implementation contract.

## Risks
This is one of the most sensitive numeric kernels in the subset. Table layout, rounding-mode manipulation, split-constant reduction, and exponent packing must all stay aligned; a subtle bug can cause wrong rounding across a huge swath of libquadmath.

## Test/Build Signals
The comments describe a correctly-rounded design goal but no tests live here. Build success requires fenv support and the table header; runtime behavior exposes underflow/overflow boundaries and depends on restoring the caller’s floating-point environment correctly.
