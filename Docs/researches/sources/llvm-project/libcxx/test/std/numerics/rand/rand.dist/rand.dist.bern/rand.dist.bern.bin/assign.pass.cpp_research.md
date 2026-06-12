# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.bern/rand.dist.bern.bin/assign.pass.cpp

## Purpose
Confirms copy assignment for `standard random distribution` preserves parameters and distribution equality semantics after assigning one distribution object to another. Source comments target: template<class IntType = int> class binomial_distribution binomial_distribution& operator=(const binomial_distribution&); Directives: XFAIL: LLVM-LIBC-FIXME

## Important APIs/Data Structures
Primary APIs and symbols: standard random distribution. Data fixtures: small automatic distribution objects and scalar parameters form the complete fixture.

## Control Flow
Defines helper function(s) test1 and calls them from `main` to separate scenarios. `main` constructs local fixtures, performs direct assertions, and returns zero on success. The pass/fail signal is assertion-driven with 2 explicit assertion expression(s).

## Dependencies
standard headers: `random`, `cassert`; libc++ test support: `test_macros.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests; the file is an executable `.pass.cpp` test that validates the public behavior of `standard random distribution`.

## Risks
The main risk is a silent mismatch between stored parameters and observable accessors or equality operators after implementation changes.

## Test/Build Signals
has an `XFAIL` directive; runtime success is no assertion failure and `main` returning `0`.
