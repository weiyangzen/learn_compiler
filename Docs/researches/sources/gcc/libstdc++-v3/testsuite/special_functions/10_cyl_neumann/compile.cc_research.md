# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/10_cyl_neumann/compile.cc

## Purpose
This compile-only test checks that `std::cyl_neumann` and its typed wrappers are declared in `<cmath>` under the special-functions feature gate.

## Important APIs and Data Structures
- `std::cyl_neumann`, `std::cyl_neumannf`, and `std::cyl_neumannl`.
- Scalar locals for `nu` and `x`.

## Control Flow
`test01()` builds representative inputs and invokes each overload exactly once. The test passes if the translation unit compiles.

## Dependencies
- `<cmath>`.
- C++11 DejaGNU compile harness.
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
This is the fast declaration-level guard for the Neumann API surface in `namespace std`.

## Risks
- It catches missing names but not runtime or numerical regressions.
- Only direct same-type overload calls are sampled.

## Test/Build Signals
- `dg-do compile` signals a pure header-availability check.
- The absence of any harness includes is intentional and keeps the probe minimal.

