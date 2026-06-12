# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/18_riemann_zeta/compile_2.cc

## Purpose
This compile-only test verifies that the global C-header names `riemann_zeta`, `riemann_zetaf`, and `riemann_zetal` are available from `<math.h>` in C++11 mode.

## Important APIs/Data Structures
- `riemann_zeta`, `riemann_zetaf`, `riemann_zetal`
- Local finite inputs `xf`, `xd`, `xl`

## Control Flow
`test01()` calls the three global-name APIs and returns. Compilation is the only success criterion.

## Dependencies
- `<math.h>`
- `dg-do compile { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
It complements the `<cmath>` compile test by covering the alternate header surface that some C++ code may still rely on.

## Risks
- No semantic checks.
- Does not cover interactions with namespace-qualified calls.

## Test/Build Signals
- Expected action: compile cleanly.
- Failure means the C-header compatibility declarations are broken or absent.
