# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/17_hyperg/compile_cxx17.cc

## Purpose
Compile-only C++17 regression test for TR1 hypergeometric access under strict standard mode. It documents that the hypergeometric function is not provided in `std` in strict `-std=c++17`, but must remain available as `std::tr1::hyperg`.

## Important APIs/Data Structures
The only API touched is `std::tr1::hyperg(double, double, double, double)`. The file uses one call expression and no support structures.

## Control Flow
`test01()` performs a single cast-to-void call into `std::tr1::hyperg`. If the symbol is visible in strict C++17 mode, compilation succeeds; otherwise the test fails immediately at name lookup.

## Dependencies
Dependencies are `<tr1/cmath>` plus the strict-standards configuration injected by DejaGnu.

## Integration Points
This bridges older TR1 math facilities with post-C++17 standard mode behavior. It is specifically guarding the compatibility layer that reuses newer implementations without dropping the historical `std::tr1` entry point.

## Risks
The regression is narrowly scoped to one symbol and one language mode. It does not validate any other TR1 special functions, nor does it check execution or overload completeness.

## Test/Build Signals
DejaGnu directives are `dg-do compile { target c++17 ; dg-add-options strict_std `. The important signals are `target c++17` and `strict_std`, which make the namespace-availability check meaningful.
