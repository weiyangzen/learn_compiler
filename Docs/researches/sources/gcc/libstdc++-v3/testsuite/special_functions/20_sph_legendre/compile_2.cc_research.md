# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/20_sph_legendre/compile_2.cc

## Purpose
Checks that the C-style spherical Legendre declarations are usable from `<math.h>` in compile-only mode.

## Important APIs/Data Structures
It calls the unqualified `sph_legendre`, `sph_legendref`, and `sph_legendrel` functions for `float`, `double`, and `long double` inputs.

## Control Flow
`test01` builds a minimal argument set and emits each call expression once; there is no runtime path and no assertions.

## Dependencies
The file only includes `<math.h>` and depends on the same `__STDCPP_WANT_MATH_SPEC_FUNCS__` opt-in used by the C++ header variant.

## Integration Points
It complements `compile.cc` by checking the C header exposure path that libstdc++ maintains for these special functions.

## Risks
Coverage is intentionally narrow, so ABI or semantic regressions would not show up here if the names still compile.

## Test/Build Signals
Successful compilation under the `dg-do compile { target c++11 }` directive is the only expected build signal.
