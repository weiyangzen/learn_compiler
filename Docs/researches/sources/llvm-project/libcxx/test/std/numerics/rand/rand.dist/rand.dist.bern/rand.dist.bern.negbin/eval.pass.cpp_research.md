# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.bern/rand.dist.bern.negbin/eval.pass.cpp

## Purpose
Runs generated samples through `standard random distribution` and checks result ranges plus statistical properties or bucket frequencies against the expected random distribution. Source comments target: template<class IntType = int> class negative_binomial_distribution template<class _URNG> result_type operator()(_URNG& g); Directives: REQUIRES: long_tests; ADDITIONAL_COMPILE_FLAGS(msan): -O1; ADDITIONAL_COMPILE_FLAGS(tsan): -O1

## Important APIs/Data Structures
Primary APIs and symbols: standard random distribution, `result_type`, `min()`, `max()`, `operator()`. Data fixtures: `result_type` is asserted or used for generated values; `std::vector` stores probabilities, intervals, densities, or generated samples; `std::minstd_rand` supplies deterministic random input; `std::mt19937` supplies deterministic random input.

## Control Flow
Defines helper function(s) test1, test2, test3, test4, test5, test6, tests and calls them from `main` to separate scenarios. Uses an actual templated helper in the test code to repeat checks across result or real types. `main` constructs local fixtures, performs direct assertions, and returns zero on success. Sampling loops collect generated values, then aggregate counts or moments before comparing them with expected tolerances. The pass/fail signal is assertion-driven with 30 explicit assertion expression(s).

## Dependencies
standard headers: `random`, `cassert`, `cmath`, `numeric`, `vector`; libc++ test support: `test_macros.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests; the file is an executable `.pass.cpp` test that validates the public behavior of `standard random distribution`. It carries a compile-flag annotation for a compiler-specific diagnostic interaction. The `REQUIRES: long_tests` marker means the test participates only when the long-test feature is enabled.

## Risks
Statistical assertions can be sensitive to algorithm changes, sample counts, floating-point precision, and deterministic engine behavior.

## Test/Build Signals
marked `REQUIRES: long_tests`; adds compiler-specific compile flags; runtime success is no assertion failure and `main` returning `0`.
