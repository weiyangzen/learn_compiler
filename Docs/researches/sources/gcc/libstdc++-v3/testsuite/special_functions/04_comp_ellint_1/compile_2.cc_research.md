# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/04_comp_ellint_1/compile_2.cc

## Purpose
This compile-only test validates the `<math.h>` declarations for complete elliptic integral of the first kind.

## Important APIs/Data Structures
- `comp_ellint_1`
- `comp_ellint_1f`
- `comp_ellint_1l`

## Control Flow
- `test01()` calls the global-name functions with representative floating-point arguments.
- Build success is the only expected outcome.

## Dependencies
- `<math.h>`
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
- It complements the `<cmath>` version by covering the alternate header surface.

## Risks
- No runtime validation.

## Test/Build Signals
- `dg-do compile`
- Requires the special-functions macro.
