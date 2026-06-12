# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/10_cyl_bessel_k/airy.cc

## Purpose
This compile-only regression test targets libstdc++ bug 56430 in the internal `__airy` helper. It exists to make sure the helper can be called from the relevant namespace without triggering the historical invalid `return`-statement diagnostic.

## Important APIs/Data Structures
The important API is the internal helper `__detail::__airy(x, Ai, Bi, Aip, Bip)`, accessed as `std::tr1::__detail::__airy` before C++17 and `std::__detail::__airy` afterward. The outputs are plain `double` locals holding Airy function values and derivatives.

## Control Flow
`test01` sets `x = 1.0`, selects the namespace via a preprocessor branch on `__cplusplus`, and calls `__airy`. There is no runtime assertion or `main`; successful compilation is the test condition.

## Dependencies
It includes only `<tr1/cmath>`. The test relies on the header exposing the internal helper declaration in the expected implementation namespace.

## Integration Points
Although stored under the `cyl_bessel_k` directory, this file is really a regression for an internal support routine used by special-function code. It helps preserve buildability across the transition from TR1 implementation namespaces to the later standard-library layout.

## Risks
Because it is compile-only and calls an internal API, it says nothing about numeric correctness or ABI stability for user code. It also bakes in namespace knowledge that could legitimately change if internals are refactored, so the test is tightly coupled to implementation structure.

## Test/Build Signals
The directive is `dg-do compile`. The key signal is that both pre-C++17 and post-C++14 namespace spellings compile in the intended language modes.
