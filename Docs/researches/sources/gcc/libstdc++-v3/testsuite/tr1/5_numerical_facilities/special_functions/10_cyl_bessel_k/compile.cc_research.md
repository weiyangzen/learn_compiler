# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/10_cyl_bessel_k/compile.cc

## Purpose
This compile-only test ensures the namespace-qualified TR1 Bessel-K APIs are declared by `<tr1/cmath>`. It protects interface availability rather than numeric behavior.

## Important APIs/Data Structures
The exercised functions are `std::tr1::cyl_bessel_k`, `std::tr1::cyl_bessel_kf`, and `std::tr1::cyl_bessel_kl`. The test uses only local float, double, and long double variables.

## Control Flow
`test01` initializes sample order/argument pairs and issues the five calls needed to cover the overload set. There is no runtime path or result checking.

## Dependencies
The only include is `<tr1/cmath>`. Successful compilation depends on that header exposing the TR1 names in `std::tr1`.

## Integration Points
This file is one layer in the TR1 public-interface validation strategy. It gives fast feedback that the C++ wrapper header still exports Bessel-K before runtime tests are considered.

## Risks
Compile success alone cannot prove correct results, code generation, or linkage under real programs. The chosen inputs are representative but minimal, so overload corner cases remain untested.

## Test/Build Signals
The file is marked `dg-do compile`. Passing means the namespace-qualified Bessel-K declarations are available for all standard floating-point widths.
