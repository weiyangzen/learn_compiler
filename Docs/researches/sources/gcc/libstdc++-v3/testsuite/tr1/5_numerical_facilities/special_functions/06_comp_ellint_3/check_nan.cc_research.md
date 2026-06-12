# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/06_comp_ellint_3/check_nan.cc

## Purpose
This runtime test checks NaN propagation for the two-argument TR1 complete elliptic integral of the third kind, `comp_ellint_3`.

## Important APIs/Data Structures
- `std::tr1::comp_ellint_3`, `comp_ellint_3f`, and `comp_ellint_3l`
- `std::numeric_limits<...>::quiet_NaN()`
- `std::tr1::isnan<T>`
- `VERIFY` from the testsuite harness

## Control Flow
- `test01` passes NaN in the `k` parameter while keeping `nu` finite at zero.
- `test02` passes NaN in the `nu` parameter while keeping `k` finite at one.
- Each test calls all float-family overloads and requires every result to be NaN.
- `main` executes both subtests.

## Dependencies
- `<tr1/cmath>`
- `<testsuite_hooks.h>`

## Integration Points
- This file specifically guards exceptional-input semantics for a two-parameter special function, which is broader than the one-argument NaN tests nearby.
- It exercises both the generic and suffixed APIs exposed by libstdc++ TR1.

## Risks
- It does not test the case where both arguments are NaN simultaneously.
- Non-NaN edge cases such as poles or near-singular parameter combinations are outside scope.

## Test/Build Signals
- `dg-require-c-std` plus `dg-add-options ieee` show the test assumes IEEE floating-point support.
- Any failed `VERIFY` is a runtime regression signal.
