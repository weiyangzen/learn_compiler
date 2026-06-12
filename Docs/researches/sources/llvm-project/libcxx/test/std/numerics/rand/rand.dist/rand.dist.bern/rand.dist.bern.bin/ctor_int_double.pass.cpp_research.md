# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.bern/rand.dist.bern.bin/ctor_int_double.pass.cpp

## Purpose
Checks the `standard random distribution` constructor overload exercised by this file, including its default values, explicitness rules, normalized stored state, or `param_type` construction path as applicable. Source comments target: template<class IntType = int> class binomial_distribution explicit binomial_distribution(IntType t = 1, double p = 0.5); // before C++20 Directives: XFAIL: LLVM-LIBC-FIXME

## Important APIs/Data Structures
Primary APIs and symbols: standard random distribution, make_implicit/test_convertible constructor checks. Data fixtures: small automatic distribution objects and scalar parameters form the complete fixture.

## Control Flow
Defines helper function(s) test_implicit and calls them from `main` to separate scenarios. Uses an actual templated helper in the test code to repeat checks across result or real types. `main` walks through 3 scoped scenario block(s), constructing local fixtures and checking them immediately. The pass/fail signal is assertion-driven with 13 explicit assertion expression(s).

## Dependencies
standard headers: `random`, `cassert`; libc++ test support: `test_macros.h`, `make_implicit.h`, `test_convertible.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests; the file is an executable `.pass.cpp` test that validates the public behavior of `standard random distribution`. It gates standard-version-specific constructor convertibility checks through `TEST_STD_VER`.

## Risks
Constructor explicitness rules differ before and after C++20, so compatibility macros must continue to match the standard mode.

## Test/Build Signals
has an `XFAIL` directive; contains compile-time `static_assert` checks; runtime success is no assertion failure and `main` returning `0`.
