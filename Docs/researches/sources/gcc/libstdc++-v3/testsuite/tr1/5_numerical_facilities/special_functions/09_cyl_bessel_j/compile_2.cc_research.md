# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/09_cyl_bessel_j/compile_2.cc

## Purpose
This is the `<tr1/math.h>` compile smoke test for cylindrical Bessel J. It checks the legacy C-style TR1 header path and its unqualified function names.

## Important APIs/Data Structures
It calls `cyl_bessel_j`, `cyl_bessel_jf`, and `cyl_bessel_jl` directly in the global namespace. The data involved is just one set of sample scalar inputs for `float`, `double`, and `long double`.

## Control Flow
`test01` creates the example values and performs the calls; there is no `main` and no assertions beyond successful compilation. The translation unit passes if parsing and overload resolution succeed.

## Dependencies
The sole include is `<tr1/math.h>`. The file assumes that header exports the C-style TR1 symbols without namespace qualification.

## Integration Points
This complements `compile.cc` by covering the alternate public header used by some TR1-era code. It helps keep both interface surfaces synchronized inside libstdc++.

## Risks
Like other compile-only checks, it cannot catch runtime semantics, ABI mismatches, or aliasing mistakes between the global names and the underlying implementation. It also does not stress interactions with other headers that might affect unqualified lookup.

## Test/Build Signals
DejaGnu marks it `dg-do compile`. A passing result means the TR1 C-style header still exposes the expected Bessel-J APIs.
