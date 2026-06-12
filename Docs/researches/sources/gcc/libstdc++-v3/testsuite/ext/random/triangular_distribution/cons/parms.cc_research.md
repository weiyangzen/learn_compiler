# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/triangular_distribution/cons/parms.cc

## Purpose
This runtime test validates parameterized construction for `triangular_distribution` from both raw arguments and `param_type`.

## Important APIs/Data Structures
The main APIs are `__gnu_cxx::triangular_distribution<>`, nested `param_type`, `param()`, comparison on `param_type`, and the bound accessors `a()`, `b()`, `c()`, `min()`, and `max()`.

## Control Flow
`test01` constructs a distribution with explicit `a`, `b`, and `c` values and verifies all accessors. `test02` constructs a `param_type`, builds a distribution from it, and checks parameter equality and non-equality against the default parameter set.

## Dependencies
It depends on `<ext/random>` and `<testsuite_hooks.h>`.

## Integration Points
The test covers the parameter object API that other random-distribution facilities rely on for reset-free reconfiguration.

## Risks
It verifies parameter storage only; it does not check whether sampled results actually follow the configured triangular law.

## Test/Build Signals
This is a C++11 runtime test with `{ dg-do run { target c++11 } }` and `{ dg-require-cstdint "" }`.
