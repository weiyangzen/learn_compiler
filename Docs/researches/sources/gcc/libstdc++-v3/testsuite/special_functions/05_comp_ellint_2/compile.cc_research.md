# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/05_comp_ellint_2/compile.cc

## Purpose
This compile-only smoke test checks the `<cmath>` overload declarations for complete elliptic integral of the second kind.

## Important APIs/Data Structures
- `std::comp_ellint_2`
- `std::comp_ellint_2f`
- `std::comp_ellint_2l`

## Control Flow
- `test01()` calls the overload set with `float`, `double`, and `long double` sample inputs.
- Compilation is the only success criterion.

## Dependencies
- `<cmath>`
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
- This file guards the public `std::` header surface.

## Risks
- No runtime coverage.

## Test/Build Signals
- `dg-do compile`
- Passes if the translation unit compiles.
