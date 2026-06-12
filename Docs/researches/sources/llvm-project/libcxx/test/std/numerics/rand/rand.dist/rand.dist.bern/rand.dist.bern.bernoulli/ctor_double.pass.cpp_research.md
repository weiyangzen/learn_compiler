# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.bern/rand.dist.bern.bernoulli/ctor_double.pass.cpp

## Purpose
Checks the `standard random distribution` constructor overload exercised by this file, including its default values, explicitness rules, normalized stored state, or `param_type` construction path as applicable. Source comments target: class bernoulli_distribution explicit bernoulli_distribution(double p = 0.5);          // before C++20 bernoulli_distribution() : bernoulli_distribution(0.5) {} // C++20

## Important APIs/Data Structures
Primary APIs and symbols: standard random distribution, make_implicit/test_convertible constructor checks. Data fixtures: small automatic distribution objects and scalar parameters form the complete fixture.

## Control Flow
`main` walks through 4 scoped scenario block(s), constructing local fixtures and checking them immediately. The pass/fail signal is assertion-driven with 8 explicit assertion expression(s).

## Dependencies
standard headers: `random`, `cassert`; libc++ test support: `test_macros.h`, `make_implicit.h`, `test_convertible.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests; the file is an executable `.pass.cpp` test that validates the public behavior of `standard random distribution`. It gates standard-version-specific constructor convertibility checks through `TEST_STD_VER`.

## Risks
Constructor explicitness rules differ before and after C++20, so compatibility macros must continue to match the standard mode.

## Test/Build Signals
contains compile-time `static_assert` checks; runtime success is no assertion failure and `main` returning `0`.
