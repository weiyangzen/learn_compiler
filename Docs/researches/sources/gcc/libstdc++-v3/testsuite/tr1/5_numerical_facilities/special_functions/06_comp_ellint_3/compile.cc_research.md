# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/06_comp_ellint_3/compile.cc

## Purpose
This compile-only test validates that the TR1 `comp_ellint_3` declarations are present in `<tr1/cmath>`.

## Important APIs/Data Structures
- `std::tr1::comp_ellint_3`
- `std::tr1::comp_ellint_3f`
- `std::tr1::comp_ellint_3l`
- Local variables `kf/kd/kl` and `nuf/nud/nul` cover both arguments across the three floating-point types.

## Control Flow
- `test01` creates finite sample inputs.
- It calls the generic and typed overloads for float, double, and long double.
- The lack of `main` reflects that compilation itself is the assertion.

## Dependencies
- `<tr1/cmath>`

## Integration Points
- This is the namespace-qualified header-surface test for the two-argument elliptic integral API.

## Risks
- No runtime or accuracy checks.
- It does not probe mixed-type calls, only same-type argument pairs.

## Test/Build Signals
- `// { dg-do compile }` means any compile failure is the test failure.
