# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/22_sph_legendre/compile_2.cc

## Purpose
Compile-only smoke test for spherical Legendre TR1 special-function entry points through the C compatibility header `<tr1/math.h>`. It checks that the unqualified TR1 math names remain reachable in that header path as well as their typed suffix forms.

## Important APIs/Data Structures
The file calls `sph_legendre`, `sph_legendref`, and `sph_legendrel` with representative scalar arguments. There are no custom data structures or assertions.

## Control Flow
`test01()` builds one set of sample arguments and calls each free function name once. The test stops at compilation; there is no `main()` requirement for execution.

## Dependencies
Dependencies are `<tr1/math.h>` and the header-provided declarations it re-exports.

## Integration Points
This complements the `<tr1/cmath>` compile test by covering the alternate public include path used by TR1 clients who expect C-style names. It therefore guards header-level API parity rather than algorithmic behavior.

## Risks
Like the sibling compile test, this can miss semantic regressions, incorrect linkage, and runtime-only failures. It is also sensitive only to name exposure, not namespace pollution beyond what the test calls.

## Test/Build Signals
DejaGnu directives are `dg-do compile `. Success means the translation unit compiles without needing runtime checks.
