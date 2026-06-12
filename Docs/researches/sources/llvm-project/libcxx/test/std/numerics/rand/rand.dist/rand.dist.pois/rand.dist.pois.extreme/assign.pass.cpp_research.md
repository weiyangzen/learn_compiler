# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.pois/rand.dist.pois.extreme/assign.pass.cpp

## Purpose
Confirms copy assignment for `std::extreme_value_distribution` preserves a/b and distribution equality semantics after assigning one distribution object to another. Source comments target: template<class RealType = double> class extreme_value_distribution extreme_value_distribution& operator=(const extreme_value_distribution&);

## Important APIs/Data Structures
Primary APIs and symbols: `std::extreme_value_distribution`. Data fixtures: small automatic distribution objects and scalar parameters form the complete fixture.

## Control Flow
Defines helper function(s) test1 and calls them from `main` to separate scenarios. `main` constructs local fixtures, performs direct assertions, and returns zero on success. The pass/fail signal is assertion-driven with 2 explicit assertion expression(s).

## Dependencies
standard headers: `random`, `cassert`; libc++ test support: `test_macros.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests for Poisson-related distribution clauses; the file is an executable `.pass.cpp` test that validates the public behavior of `std::extreme_value_distribution`.

## Risks
The main risk is a silent mismatch between stored parameters and observable accessors or equality operators after implementation changes.

## Test/Build Signals
runtime success is no assertion failure and `main` returning `0`.
