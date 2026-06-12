# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/06_comp_ellint_3/compile.cc

## Purpose
This compile-only test checks the `<cmath>` overload availability for complete elliptic integral of the third kind.

## Important APIs/Data Structures
- `std::comp_ellint_3`
- `std::comp_ellint_3f`
- `std::comp_ellint_3l`
- Representative `k` and `nu` values for each floating-point precision

## Control Flow
- `test01()` constructs sample arguments and calls the overload set.
- There is no runtime driver.

## Dependencies
- `<cmath>`
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
- This file guards the public C++ header surface for the two-argument function.

## Risks
- No result checking.

## Test/Build Signals
- `dg-do compile`
- Successful compilation is the pass condition.
