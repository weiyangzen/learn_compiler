# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/06_comp_ellint_3/compile_2.cc

## Purpose
This compile-only test checks the `<math.h>` declarations for complete elliptic integral of the third kind.

## Important APIs/Data Structures
- `comp_ellint_3`
- `comp_ellint_3f`
- `comp_ellint_3l`

## Control Flow
- `test01()` issues unqualified calls with sample `k` and `nu` arguments.
- No runtime execution path exists.

## Dependencies
- `<math.h>`
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
- It complements the `<cmath>` compile smoke test by covering the C-header/global-name surface.

## Risks
- No numeric or semantic coverage.

## Test/Build Signals
- `dg-do compile`
- Passes if the translation unit compiles.
