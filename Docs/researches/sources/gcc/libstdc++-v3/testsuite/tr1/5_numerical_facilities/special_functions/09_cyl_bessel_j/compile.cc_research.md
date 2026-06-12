# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/09_cyl_bessel_j/compile.cc

## Purpose
This compile-only test checks that the C++ TR1 Bessel-J interface is declared and callable from `<tr1/cmath>`. It is an interface smoke test, not a numeric validation.

## Important APIs/Data Structures
The tested names are `std::tr1::cyl_bessel_j`, `std::tr1::cyl_bessel_jf`, and `std::tr1::cyl_bessel_jl`. The file uses local scalar inputs for float, double, and long double order/argument pairs.

## Control Flow
`test01` initializes example values and issues the five calls needed to exercise the overload family. There is no runtime entry point because compile success is the assertion.

## Dependencies
The file includes only `<tr1/cmath>`. Everything it needs must come from the public TR1 math wrapper header.

## Integration Points
This test sits at the public-header boundary for libstdc++ TR1 math support. It ensures downstream code can compile against the namespace-qualified Bessel-J APIs before any runtime tests become relevant.

## Risks
The test cannot detect bad results, link-time failures outside this translation unit, or subtle overload ambiguities not represented by the chosen literals. It also does not verify the behavior of const/volatile-qualified or templated call sites in user code.

## Test/Build Signals
The only build directive is `dg-do compile`. A pass confirms the namespace-qualified declarations exist and accept all three floating-point widths.
