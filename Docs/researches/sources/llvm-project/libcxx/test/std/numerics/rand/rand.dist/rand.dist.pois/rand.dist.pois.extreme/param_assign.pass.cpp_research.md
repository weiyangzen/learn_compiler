# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.pois/rand.dist.pois.extreme/param_assign.pass.cpp

## Purpose
Confirms assignment for `std::extreme_value_distribution::param_type` copies a/b correctly. Source comments target: template<class RealType = double> class extreme_value_distribution class param_type;

## Important APIs/Data Structures
Primary APIs and symbols: `std::extreme_value_distribution`, `param_type`, `a()`, `b()`. Data fixtures: nested `param_type` objects carry constructor parameters.

## Control Flow
`main` walks through 1 scoped scenario block(s), constructing local fixtures and checking them immediately. The pass/fail signal is assertion-driven with 2 explicit assertion expression(s).

## Dependencies
standard headers: `random`, `limits`, `cassert`; libc++ test support: `test_macros.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests for Poisson-related distribution clauses; the file is an executable `.pass.cpp` test that validates the public behavior of `std::extreme_value_distribution`.

## Risks
The main risk is a silent mismatch between stored parameters and observable accessors or equality operators after implementation changes.

## Test/Build Signals
runtime success is no assertion failure and `main` returning `0`.
