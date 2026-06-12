# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.samp/rand.dist.samp.discrete/eval_param.pass.cpp

## Purpose
Verifies the two-argument call operator `operator()(g, param_type)` for `std::discrete_distribution` using explicit parameter objects without permanently changing the distribution. Source comments target: template<class IntType = int> class discrete_distribution template<class _URNG> result_type operator()(_URNG& g, const param_type& parm); Directives: REQUIRES: long_tests

## Important APIs/Data Structures
Primary APIs and symbols: `std::discrete_distribution`, `param_type`, `result_type`, `operator()`, `probabilities()`. Data fixtures: nested `param_type` objects carry constructor parameters; `result_type` is asserted or used for generated values; `std::vector` stores probabilities, intervals, densities, or generated samples; `std::minstd_rand` supplies deterministic random input.

## Control Flow
`main` walks through 1 scoped scenario block(s), constructing local fixtures and checking them immediately. Sampling loops collect generated values, then aggregate counts or moments before comparing them with expected tolerances. The pass/fail signal is assertion-driven with 2 explicit assertion expression(s).

## Dependencies
standard headers: `cassert`, `cstdlib`, `random`, `vector`.

## Integration Points
Integrates into libc++ `<random>` conformance tests for sampling distribution clauses; the file is an executable `.pass.cpp` test that validates the public behavior of `std::discrete_distribution`. The `REQUIRES: long_tests` marker means the test participates only when the long-test feature is enabled.

## Risks
Statistical assertions can be sensitive to algorithm changes, sample counts, floating-point precision, and deterministic engine behavior. Exact floating-point comparisons are intentionally tight and may fail if normalization formulas or representation choices change.

## Test/Build Signals
marked `REQUIRES: long_tests`; runtime success is no assertion failure and `main` returning `0`.
