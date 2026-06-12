# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.pois/rand.dist.pois.extreme/eval_param.pass.cpp

## Purpose
Verifies the two-argument call operator `operator()(g, param_type)` for `std::extreme_value_distribution` using explicit parameter objects without permanently changing the distribution. Source comments target: template<class RealType = double> class extreme_value_distribution template<class _URNG> result_type operator()(_URNG& g, const param_type& parm); Directives: REQUIRES: long_tests

## Important APIs/Data Structures
Primary APIs and symbols: `std::extreme_value_distribution`, `param_type`, `result_type`, `operator()`, `a()`, `b()`. Data fixtures: nested `param_type` objects carry constructor parameters; `result_type` is asserted or used for generated values; `std::vector` stores probabilities, intervals, densities, or generated samples; `std::mt19937` supplies deterministic random input.

## Control Flow
Defines helper function(s) test1, test2, test3, test4 and calls them from `main` to separate scenarios. Uses an actual templated helper in the test code to repeat checks across result or real types. `main` constructs local fixtures, performs direct assertions, and returns zero on success. Sampling loops collect generated values, then aggregate counts or moments before comparing them with expected tolerances. The pass/fail signal is assertion-driven with 16 explicit assertion expression(s).

## Dependencies
standard headers: `random`, `cassert`, `cmath`, `numeric`, `vector`; libc++ test support: `test_macros.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests for Poisson-related distribution clauses; the file is an executable `.pass.cpp` test that validates the public behavior of `std::extreme_value_distribution`. The `REQUIRES: long_tests` marker means the test participates only when the long-test feature is enabled.

## Risks
Statistical assertions can be sensitive to algorithm changes, sample counts, floating-point precision, and deterministic engine behavior.

## Test/Build Signals
marked `REQUIRES: long_tests`; runtime success is no assertion failure and `main` returning `0`.
