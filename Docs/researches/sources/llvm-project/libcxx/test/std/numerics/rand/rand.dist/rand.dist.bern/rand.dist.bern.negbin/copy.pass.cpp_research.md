# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.bern/rand.dist.bern.negbin/copy.pass.cpp

## Purpose
Confirms copy construction for `standard random distribution` produces an independent distribution object with the same observable parameters as the source. Source comments target: template<class IntType = int> class negative_binomial_distribution negative_binomial_distribution(const negative_binomial_distribution&);

## Important APIs/Data Structures
Primary APIs and symbols: standard random distribution. Data fixtures: small automatic distribution objects and scalar parameters form the complete fixture.

## Control Flow
Defines helper function(s) test1 and calls them from `main` to separate scenarios. `main` constructs local fixtures, performs direct assertions, and returns zero on success. The pass/fail signal is assertion-driven with 1 explicit assertion expression(s).

## Dependencies
standard headers: `random`, `cassert`; libc++ test support: `test_macros.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests; the file is an executable `.pass.cpp` test that validates the public behavior of `standard random distribution`.

## Risks
The main risk is a silent mismatch between stored parameters and observable accessors or equality operators after implementation changes.

## Test/Build Signals
runtime success is no assertion failure and `main` returning `0`.
