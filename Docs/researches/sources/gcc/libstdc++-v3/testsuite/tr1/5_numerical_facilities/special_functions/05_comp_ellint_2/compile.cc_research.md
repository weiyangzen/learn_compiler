# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/05_comp_ellint_2/compile.cc

## Purpose
This compile-only test checks that TR1 declarations for `comp_ellint_2` are available from `<tr1/cmath>`.

## Important APIs/Data Structures
- `std::tr1::comp_ellint_2`
- `std::tr1::comp_ellint_2f`
- `std::tr1::comp_ellint_2l`
- Local scalar variables stand in for the supported floating-point argument types.

## Control Flow
- `test01` creates `float`, `double`, and `long double` arguments.
- It calls the generic and typed overloads.
- There is no runtime path; successful compilation is the signal.

## Dependencies
- `<tr1/cmath>`

## Integration Points
- Confirms the header and namespace plumbing for the TR1 second complete elliptic integral.
- Serves as a lightweight complement to accuracy and NaN-behavior tests.

## Risks
- No runtime verification.
- No checks for overload return type exactness beyond what call compilation implies.

## Test/Build Signals
- `// { dg-do compile }` makes this a pure translation test.
