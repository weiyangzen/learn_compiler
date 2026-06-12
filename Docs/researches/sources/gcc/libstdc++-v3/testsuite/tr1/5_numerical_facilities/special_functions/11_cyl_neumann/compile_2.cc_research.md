# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/11_cyl_neumann/compile_2.cc

## Purpose
This is the compile-only validation for the `<tr1/math.h>` exposure of Neumann functions. It ensures the unqualified TR1 names compile.

## Important APIs/Data Structures
The file exercises `cyl_neumann`, `cyl_neumannf`, and `cyl_neumannl` in the global namespace. Only local scalar inputs are used.

## Control Flow
`test01` initializes one example set of inputs and calls the functions. Since this is a compile test, the translation unit passes if those names resolve successfully.

## Dependencies
It depends on `<tr1/math.h>` to declare the C-style TR1 entry points. No other support code is required.

## Integration Points
This complements `compile.cc` by validating the alternate public header path that legacy TR1 code may include. It keeps both entry surfaces aligned for the Neumann family.

## Risks
Like all compile-only checks here, it cannot prove correct computation or runtime integration. It also does not test interplay with other headers that might affect global-namespace visibility.

## Test/Build Signals
The DejaGnu directive is `dg-do compile`. Success means `<tr1/math.h>` still exports the expected Neumann APIs.
