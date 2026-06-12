# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/16_hermite/check_value.cc

## Purpose
This is the large table-driven runtime accuracy test for `std::tr1::hermite`. It compares computed Hermite polynomial values against GNU Scientific Library reference data across many polynomial orders and input magnitudes, enforcing a relative-error tolerance of roughly `2.5e-13` on the retained cases.

## Important APIs/data structures
- `std::tr1::hermite`: the only evaluation entry point used by the driver.
- `testcase_hermite<double>` from `specfun_testcase.h`: record type carrying expected result `f0`, order `n`, input `x`, and an extra trailing field used by the common testcase format.
- Fifteen datasets `data001` through `data015` with companion tolerances `toler001` through `toler015`.
- Dataset comments document GSL comparison statistics and, for some high-order regimes, known divergence to `inf`/`NaN`.
- The templated `test(...)` function computes maximum absolute and fractional error and asserts on `max_abs_frac`.

## Control flow
The file is mostly embedded reference tables. Early tables sweep dense `x` ranges for smaller orders such as `n=0,1,2,5,10,20,50,100`; later tables use shorter spot checks for larger magnitudes and orders including `8,18,32,50,72,128,200`. `test(...)` iterates one dataset at a time, calls `std::tr1::hermite(data[i].n, data[i].x)`, updates error maxima, suppresses relative-error computation when values are near machine epsilon, and verifies the final maximum fractional error stays below the dataset tolerance. `main()` invokes `test(...)` sequentially for all fifteen datasets.

## Dependencies
- `<limits>` for machine epsilon.
- `<tr1/cmath>` for `hermite` and `std::abs`.
- `<specfun_testcase.h>` for the testcase structure.
- `<testsuite_hooks.h>` or the debug `VERIFY` macro branch.
- DejaGnu directives:
  - `dg-do run { target c++11 }`
  - `dg-options "-D__STDCPP_WANT_MATH_SPEC_FUNCS__"`

## Integration points
This file is one of the heavier numerical conformance assets in the TR1 special-functions suite. It uses the shared `specfun_testcase.h` infrastructure and the opt-in math-special-functions macro path, so it serves both as an algorithmic regression net and as validation that the exposed Hermite interface remains numerically aligned with external reference data.

## Risks
- The file is `double`-only despite the underlying API supporting multiple floating types.
- Very large orders and arguments are only partially covered; the comments explicitly record divergence for some omitted `n=200`, `n=1250`, and `n=5000` cases, which signals known overflow or instability boundaries outside the asserted tables.
- The duplicated presence of order `50` in separate datasets means readers must inspect the tables carefully to understand whether they cover dense sweeps or sparse high-range probes.
- Since acceptance is based on relative error away from zero, tiny exact-zero or near-zero regions may receive weaker scrutiny.

## Test/build signals
- The embedded GSL statistics make this file self-describing as a numeric accuracy benchmark.
- The divergence comments are valuable negative signals: they document where the implementation or comparison ceased to be meaningful enough for direct assertion, which helps interpret the limits of current coverage.
- Running under C++11 with `__STDCPP_WANT_MATH_SPEC_FUNCS__` shows the test is meant to validate the standardized special-function exposure path, even though the call site remains `std::tr1::hermite`.
