# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/negative_binomial_distribution/operators/values.cc

## Purpose
- This run-time test compares generated samples from `std::negative_binomial_distribution` against helper-model expectations. It is the subset's statistical sanity check rather than a pure API smoke test.

## Important APIs/Data Structures
- `std::negative_binomial_distribution` is the primary type under test.
- Key member calls exercised: `bind()`.
- Harness helpers: random-test helpers from `testsuite_random.h`.
- Supporting types appearing in the test body: `std::mt19937`.

## Control Flow
- The test logic is organized into `test01`.
- Most of the coverage comes from successful compilation of the declared objects and constructor or operator calls.
- The test binds an engine to the distribution and delegates repeated sampling checks to the testsuite statistical helper.

## Dependencies
- Headers: `<random>`, `<functional>`, `<testsuite_random.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++11 } }`; `{ dg-require-cstdint "" }`; `{ dg-require-cmath "" }`; `{ dg-additional-options "-DSIMULATOR_TEST" { target simulator } }`.
- Simulator builds can redefine sample-count arguments to keep probabilistic checks tractable on slower targets.

## Integration Points
- The test is annotated against these standard-facing clauses: `26.5.8.3.4 Class template negative_binomial_distribution`.
- It also relies on random-specific helper utilities supplied by the testsuite, rather than reimplementing probability checks inline.

## Risks
- Statistical checks increase confidence in the sampled distribution, but they still cover only a few parameter sets and can miss subtler bias issues.

## Test/Build Signals
- primary mode: `run`, language target: `C++11`.
- Notable build constraints: `{ dg-require-cstdint "" }`; `{ dg-additional-options "-DSIMULATOR_TEST" { target simulator } }`.
