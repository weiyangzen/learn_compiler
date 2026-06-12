# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/08_cyl_bessel_j/compile_2.cc

## Purpose
This is the C header variant of the compile-smoke test for cylindrical Bessel J. It verifies that the non-`std::` names exposed through `<math.h>` are callable when libstdc++ special functions are enabled.

## Important APIs and Data Structures
- Global-namespace `cyl_bessel_j`, `cyl_bessel_jf`, and `cyl_bessel_jl`.
- Plain floating-point locals only; no helper structs or harness code.

## Control Flow
`test01()` initializes `float`, `double`, and `long double` inputs and calls each global-name function once. The body has no assertions, so success is determined entirely by compilation.

## Dependencies
- `<math.h>` rather than `<cmath>`.
- C++11 compile-only DejaGNU directive.
- `__STDCPP_WANT_MATH_SPEC_FUNCS__` for declaration exposure.

## Integration Points
This complements `compile.cc` by checking the C-compatibility surface, not just the standard namespace wrappers. Together the two compile tests cover both expected include styles that downstream code may use.

## Risks
- Namespace exposure rules are implementation-sensitive, so this test can fail on header refactors even when the numeric implementation is unchanged.
- Like the other compile-only probe, it provides no runtime or ABI validation.

## Test/Build Signals
- `dg-do compile` makes this a declaration-availability check.
- Using `<math.h>` and unqualified names is the key build signal differentiating it from the `<cmath>` test.

