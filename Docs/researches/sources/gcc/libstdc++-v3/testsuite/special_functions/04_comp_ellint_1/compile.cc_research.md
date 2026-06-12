# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/04_comp_ellint_1/compile.cc

## Purpose
This compile-only file checks that the `<cmath>` complete elliptic integral of the first kind overloads are available.

## Important APIs/Data Structures
- `std::comp_ellint_1`
- `std::comp_ellint_1f`
- `std::comp_ellint_1l`

## Control Flow
- `test01()` creates `float`, `double`, and `long double` inputs and calls each overload.
- No runtime assertions are present.

## Dependencies
- `<cmath>`
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
- This is surface-area validation for the public C++ header path.

## Risks
- No numeric or edge-case coverage.

## Test/Build Signals
- `dg-do compile`
- Passes on successful compilation.
