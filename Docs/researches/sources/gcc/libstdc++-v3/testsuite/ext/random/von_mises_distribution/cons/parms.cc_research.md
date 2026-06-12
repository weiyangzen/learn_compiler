# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/von_mises_distribution/cons/parms.cc

## Purpose
This runtime test validates parameterized construction for `von_mises_distribution` using both direct arguments and the nested `param_type`.

## Important APIs/Data Structures
It uses `__gnu_cxx::von_mises_distribution<>`, `param_type`, `mu()`, `kappa()`, `param()`, parameter comparison operators, and `__math_constants<double>::__pi`.

## Control Flow
`test01` builds a distribution with `mu = 1.5` and `kappa = 3.0` and verifies its accessors and fixed range. `test02` constructs a matching `param_type`, builds from it, verifies `param()` equality, and checks non-equality against the default parameter object.

## Dependencies
The file depends on `<ext/random>` and `<testsuite_hooks.h>`.

## Integration Points
It exercises the reconfiguration surface that generic code uses when treating distributions as value objects with swappable parameter sets.

## Risks
The test validates stored parameters only, not whether the generated circular distribution matches those parameters numerically.

## Test/Build Signals
The file is a C++11 runtime test gated by `{ dg-require-cstdint "" }`.
