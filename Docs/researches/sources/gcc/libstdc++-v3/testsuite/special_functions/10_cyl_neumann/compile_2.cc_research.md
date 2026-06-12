# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/10_cyl_neumann/compile_2.cc

## Purpose
This is the `<math.h>` compile probe for the global-name cylindrical Neumann APIs.

## Important APIs and Data Structures
- Global `cyl_neumann`, `cyl_neumannf`, and `cyl_neumannl`.
- Plain local floating-point variables.

## Control Flow
`test01()` prepares one input pair per floating-point type and calls the unqualified names. No runtime work occurs.

## Dependencies
- `<math.h>`.
- C++11 compile-only DejaGNU harness.
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
It verifies the compatibility layer for code that includes C math headers instead of `<cmath>`.

## Risks
- Sensitive to header namespace policy changes.
- No ABI, linkage, or result validation.

## Test/Build Signals
- The file's only real signal is successful compilation of global-name calls from `<math.h>`.

