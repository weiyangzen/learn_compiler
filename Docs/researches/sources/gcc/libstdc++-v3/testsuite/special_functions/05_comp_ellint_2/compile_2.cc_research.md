# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/05_comp_ellint_2/compile_2.cc

## Purpose
This compile-only file checks the `<math.h>` declarations for complete elliptic integral of the second kind.

## Important APIs/Data Structures
- `comp_ellint_2`
- `comp_ellint_2f`
- `comp_ellint_2l`

## Control Flow
- `test01()` issues unqualified calls using representative floating-point arguments.
- There is no runtime path.

## Dependencies
- `<math.h>`
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
- It complements the `<cmath>` compile test by covering the global-name access path.

## Risks
- No numeric verification.

## Test/Build Signals
- `dg-do compile`
- Successful compilation is sufficient.
