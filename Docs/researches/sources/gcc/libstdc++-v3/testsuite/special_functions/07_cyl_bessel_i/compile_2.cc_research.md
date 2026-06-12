# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/07_cyl_bessel_i/compile_2.cc

## Purpose
This compile-only test checks the `<math.h>` declarations for modified cylindrical Bessel `I`.

## Important APIs/Data Structures
- `cyl_bessel_i`
- `cyl_bessel_if`
- `cyl_bessel_il`

## Control Flow
- `test01()` calls the global-name functions with representative order and argument values.
- There is no runtime path.

## Dependencies
- `<math.h>`
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
- It complements the `<cmath>` compile test by covering unqualified access through the C header.

## Risks
- No semantic coverage.

## Test/Build Signals
- `dg-do compile`
- Passes on successful translation.
