# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.pois/rand.dist.pois.extreme/ctor_double_double.pass.cpp

## Purpose
Checks the `std::extreme_value_distribution` constructor overload exercised by this file, including its default values, explicitness rules, normalized stored state, or `param_type` construction path as applicable. Source comments target: template<class RealType = double> class extreme_value_distribution explicit extreme_value_distribution(RealType a = 0.0, RealType b = 1.0); // before C++20

## Important APIs/Data Structures
Primary APIs and symbols: `std::extreme_value_distribution`, `a()`, `b()`, make_implicit/test_convertible constructor checks. Data fixtures: small automatic distribution objects and scalar parameters form the complete fixture.

## Control Flow
Defines helper function(s) test_implicit and calls them from `main` to separate scenarios. Uses an actual templated helper in the test code to repeat checks across result or real types. `main` walks through 3 scoped scenario block(s), constructing local fixtures and checking them immediately. The pass/fail signal is assertion-driven with 13 explicit assertion expression(s).

## Dependencies
standard headers: `random`, `cassert`; libc++ test support: `test_macros.h`, `make_implicit.h`, `test_convertible.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests for Poisson-related distribution clauses; the file is an executable `.pass.cpp` test that validates the public behavior of `std::extreme_value_distribution`. It gates standard-version-specific constructor convertibility checks through `TEST_STD_VER`.

## Risks
Constructor explicitness rules differ before and after C++20, so compatibility macros must continue to match the standard mode.

## Test/Build Signals
contains compile-time `static_assert` checks; runtime success is no assertion failure and `main` returning `0`.
