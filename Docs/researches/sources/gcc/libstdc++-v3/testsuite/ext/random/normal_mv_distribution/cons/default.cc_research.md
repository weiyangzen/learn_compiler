# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/normal_mv_distribution/cons/default.cc

## Purpose
This file validates constructor behavior for the multivariate normal distribution extension, checking default or explicit parameter initialization and the exposed mean/variance-covariance accessors.

## Important APIs/Data Structures
- `__gnu_cxx::normal_mv_distribution<N, RealType>`
- `param_type`
- `mean()`
- `varcov()`
- `min()`
- `max()`

## Control Flow
The test constructs a distribution in `test01()` or `test02()`, then uses `VERIFY` to inspect the stored mean vector, covariance representation, parameter object, and reported numeric range bounds. Constructor overloads taking direct parameters and `param_type` are both exercised where present.

## Dependencies
- `ext/random`
- `testsuite_hooks.h`

## Integration Points
This integrates with the extension-random testsuite as a conformance check for the multivariate distribution API surface rather than a statistical-quality test.

## Risks
The file assumes the public `mean()` and `varcov()` accessors expose stable semantics. It does not validate generated samples or numerical robustness of decomposition internals.

## Test/Build Signals
These are runtime C++11 tests; success depends on compilation under the requested mode and all `VERIFY` checks passing. DejaGNU directives present include: { dg-do run { target c++11 } }; { dg-require-cstdint "" }.
