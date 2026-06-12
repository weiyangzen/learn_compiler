# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/05_comp_ellint_2/check_nan.cc

## Purpose
This runtime test verifies NaN propagation for `std::tr1::comp_ellint_2`, the complete elliptic integral of the second kind.

## Important APIs/Data Structures
- `std::tr1::comp_ellint_2`, `comp_ellint_2f`, and `comp_ellint_2l` are the target APIs.
- `std::numeric_limits<...>::quiet_NaN()` builds NaN inputs.
- `std::tr1::isnan<T>` is used for typed result validation.
- `VERIFY` from `testsuite_hooks.h` records failures.

## Control Flow
- `test01` creates NaN values for `float`, `double`, and `long double`.
- It calls each overload with NaN in the only argument position and stores the return values.
- Five `VERIFY` checks require every result to be NaN.
- `main` runs `test01`.

## Dependencies
- `<tr1/cmath>` for the special functions and `isnan`.
- `<testsuite_hooks.h>` for assertions.
- `<limits>` is reached transitively through the numeric-limits usage pattern in this file's declarations.

## Integration Points
- This is an IEEE-behavior regression guard for libstdc++'s TR1 special-functions layer.
- It complements value tests by focusing on exceptional input semantics instead of reference tables.

## Risks
- Only NaN input is tested; infinities, domain boundaries, and signed-zero behavior are not covered.
- The test assumes the target supports quiet NaNs and IEEE options.

## Test/Build Signals
- `// { dg-require-c-std "" }` and `// { dg-add-options ieee }` declare dependence on IEEE floating-point behavior.
- Runtime failure is any `VERIFY` rejecting NaN propagation.
