# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.pois/rand.dist.pois.poisson/eval.pass.cpp

## Purpose
Runs generated samples through `std::poisson_distribution` and checks result ranges plus statistical properties or bucket frequencies against the expected integer Poisson distribution. Source comments target: template<class IntType = int> class poisson_distribution template<class _URNG> result_type operator()(_URNG& g); Directives: REQUIRES: long_tests

## Important APIs/Data Structures
Primary APIs and symbols: `std::poisson_distribution`, `result_type`, `min()`, `max()`, `operator()`, `mean()`. Data fixtures: `result_type` is asserted or used for generated values; `std::vector` stores probabilities, intervals, densities, or generated samples; `std::minstd_rand` supplies deterministic random input; `std::mt19937` supplies deterministic random input.

## Control Flow
Defines helper function(s) test_bad_ranges, tests and calls them from `main` to separate scenarios. Uses an actual templated helper in the test code to repeat checks across result or real types. `main` constructs local fixtures, performs direct assertions, and returns zero on success. Sampling loops collect generated values, then aggregate counts or moments before comparing them with expected tolerances. The pass/fail signal is assertion-driven with 15 explicit assertion expression(s).

## Dependencies
standard headers: `cassert`, `cmath`, `cstdint`, `limits`, `numeric`, `random`, `vector`; libc++ test support: `test_macros.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests for Poisson-related distribution clauses; the file is an executable `.pass.cpp` test that validates the public behavior of `std::poisson_distribution`. The `REQUIRES: long_tests` marker means the test participates only when the long-test feature is enabled.

## Risks
Statistical assertions can be sensitive to algorithm changes, sample counts, floating-point precision, and deterministic engine behavior. Boundary values near numeric limits may expose overflow, truncation, or infinite-loop bugs in distribution algorithms.

## Test/Build Signals
marked `REQUIRES: long_tests`; runtime success is no assertion failure and `main` returning `0`.
