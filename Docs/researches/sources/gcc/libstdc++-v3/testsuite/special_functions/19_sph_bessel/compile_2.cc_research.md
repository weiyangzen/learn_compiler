# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/19_sph_bessel/compile_2.cc

## Purpose
This compile-only test checks that the `<math.h>` global-name spherical Bessel APIs are exposed in C++ mode.

## Important APIs/Data Structures
- `sph_bessel`, `sph_besself`, `sph_bessell`
- `unsigned int n = 0`
- Representative float, double, and long double inputs

## Control Flow
`test01()` calls the global entry points and returns. Compilation success is the only validation.

## Dependencies
- `<math.h>`
- `dg-do compile { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
It complements the `<cmath>` compile smoke test and guards the C-header compatibility surface for spherical Bessel functions.

## Risks
- No runtime behavior is checked.
- The test is sensitive only to declaration availability, not implementation linkage.

## Test/Build Signals
- Expected action: compile cleanly.
- Failure signals missing or mismatched global declarations.
