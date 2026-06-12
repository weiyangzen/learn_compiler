# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/03_beta/compile_2.cc

## Purpose
This compile-only file checks the global-name beta declarations exposed via `<math.h>`.

## Important APIs/Data Structures
- `beta`
- `betaf`
- `betal`
- Representative floating-point inputs

## Control Flow
- `test01()` constructs sample arguments and calls the unqualified functions.
- Success is determined at compile time only.

## Dependencies
- `<math.h>`
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
- It complements the `<cmath>` compile test by covering the C-header access path.

## Risks
- It does not inspect results or runtime behavior.
- It assumes declaration availability is the important contract for the C-header variant.

## Test/Build Signals
- `dg-do compile`
- Requires the special-functions feature macro.
