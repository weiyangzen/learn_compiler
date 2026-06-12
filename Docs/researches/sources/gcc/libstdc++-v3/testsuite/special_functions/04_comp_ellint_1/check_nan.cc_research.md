# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/04_comp_ellint_1/check_nan.cc

## Purpose
This runtime test verifies that complete elliptic integral of the first kind propagates NaN inputs.

## Important APIs/Data Structures
- `std::comp_ellint_1`, `std::comp_ellint_1f`, `std::comp_ellint_1l`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- `VERIFY`

## Control Flow
- `test01()` creates NaN `k` values for all three precisions.
- It calls each overload and asserts the result is NaN.
- `main()` executes the single test function.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- IEEE-focused DejaGNU options

## Integration Points
- It is the NaN-behavior companion to the reference-value and compile tests in `04_comp_ellint_1`.

## Risks
- Only NaN handling is checked; behavior near singularities such as `|k| -> 1` is not.

## Test/Build Signals
- `dg-do run`
- `dg-add-options ieee`
- Pass requires all five NaN checks to succeed.
