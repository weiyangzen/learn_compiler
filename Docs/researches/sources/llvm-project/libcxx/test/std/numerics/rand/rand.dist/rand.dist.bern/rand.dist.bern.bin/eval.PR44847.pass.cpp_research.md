# Research: sources/llvm-project/libcxx/test/std/numerics/rand/rand.dist/rand.dist.bern/rand.dist.bern.bin/eval.PR44847.pass.cpp

## Purpose
Researches this conformance test for `standard random distribution`. Source comments target: template<class IntType = int> class binomial_distribution template<class _URNG> result_type operator()(_URNG& g); Directives: UNSUPPORTED: no-localization; REQUIRES: long_tests

## Important APIs/Data Structures
Primary APIs and symbols: standard random distribution, `result_type`, `min()`, `max()`, `operator()`, `operator<<`, `operator>>`. Data fixtures: `result_type` is asserted or used for generated values; `std::vector` stores probabilities, intervals, densities, or generated samples; `std::mt19937` supplies deterministic random input.

## Control Flow
`main` constructs local fixtures, performs direct assertions, and returns zero on success. Sampling loops collect generated values, then aggregate counts or moments before comparing them with expected tolerances. The pass/fail signal is assertion-driven with 5 explicit assertion expression(s).

## Dependencies
standard headers: `random`, `cassert`, `cmath`, `numeric`, `sstream`, `vector`; libc++ test support: `test_macros.h`.

## Integration Points
Integrates into libc++ `<random>` conformance tests; the file is an executable `.pass.cpp` test that validates the public behavior of `standard random distribution`. The `REQUIRES: long_tests` marker means the test participates only when the long-test feature is enabled.

## Risks
Statistical assertions can be sensitive to algorithm changes, sample counts, floating-point precision, and deterministic engine behavior. I/O round-tripping depends on stable textual formatting and locale-independent parsing expectations.

## Test/Build Signals
marked `REQUIRES: long_tests`; has an `UNSUPPORTED` directive; runtime success is no assertion failure and `main` returning `0`.
