# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/12_ellint_1/check_nan.cc

## Purpose
This file verifies NaN propagation for the incomplete elliptic integral of the first kind. It checks that NaN in either modulus `k` or amplitude `phi` causes the TR1 API to return NaN.

## Important APIs/Data Structures
The tested APIs are `std::tr1::ellint_1`, `std::tr1::ellint_1f`, `std::tr1::ellint_1l`, and `std::tr1::isnan`. Finite amplitudes are created with `std::atan2(1, 1)`, while exceptional values come from `std::numeric_limits<T>::quiet_NaN()`.

## Control Flow
`test01` passes NaN as `k` with finite `phi`; `test02` passes NaN as `phi` with finite `k`. Each test evaluates five overload variants and asserts that every result is NaN, then `main` runs both tests.

## Dependencies
It includes `<tr1/cmath>` and `<testsuite_hooks.h>`, and uses DejaGnu IEEE options. The file assumes quiet NaN support for all three floating-point types.

## Integration Points
This is the exceptional-input semantic check for the TR1 `ellint_1` implementation. It complements the compile-only header tests and the value-table accuracy sweep for the same function.

## Risks
The file does not exercise infinities, branch-cut behavior, or domain constraints beyond NaN propagation. It also assumes `atan2` and `isnan` behave conventionally on the target.

## Test/Build Signals
DejaGnu requires a C standard library and adds IEEE options. A passing run means both NaN-origin scenarios yield NaN for float, double, and long double APIs.
