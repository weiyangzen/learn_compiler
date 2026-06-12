# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/08_cyl_bessel_i/compile_2.cc

## Purpose
This is the companion compile-only test for the C-style TR1 math header exposure of cylindrical modified Bessel I. It verifies that `<tr1/math.h>` provides the expected unqualified names.

## Important APIs/Data Structures
The file calls `cyl_bessel_i`, `cyl_bessel_if`, and `cyl_bessel_il` in the global namespace. Like `compile.cc`, it uses only local `float`, `double`, and `long double` scalars to drive overload lookup.

## Control Flow
`test01` constructs sample inputs and issues the five function calls. No runtime path exists; build success is the sole assertion.

## Dependencies
It depends on `<tr1/math.h>` rather than `<tr1/cmath>`. That header is expected to surface the C-compatible TR1 names without `std::tr1::` qualification.

## Integration Points
Together with `compile.cc`, this file checks both public entry styles libstdc++ advertises for TR1 math special functions. It is specifically about header/interface compatibility for codebases that use the C-style include.

## Risks
This test does not confirm that the global functions are aliases to the correct implementation, only that declarations exist and compile. It also cannot catch runtime defects or namespace pollution problems that arise only in larger mixed-header programs.

## Test/Build Signals
DejaGnu uses `dg-do compile`. A passing result means `<tr1/math.h>` exposes the expected Bessel-I names for all three floating-point widths.
