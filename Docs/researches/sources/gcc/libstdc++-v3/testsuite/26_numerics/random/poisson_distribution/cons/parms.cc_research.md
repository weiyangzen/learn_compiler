# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/poisson_distribution/cons/parms.cc

## Purpose
- This run-time test verifies direct-parameter and `param_type` construction for `std::poisson_distribution`. It also checks the observable parameter accessors and range functions associated with those constructors.

## Important APIs/Data Structures
- `std::poisson_distribution` is the primary type under test.
- Nested standard types referenced: `param_type`, `result_type`.
- Key member calls exercised: `mean()`, `min()`, `max()`, `param()`.
- Harness helpers: `VERIFY` assertions from `testsuite_hooks.h`.

## Control Flow
- The test logic is organized into `test01`, `test02`.
- Observed runtime assertions include: `u.mean() == 5.0`; `u.min() == 0`; `u.max() == std::numeric_limits<result_type>::max()`.

## Dependencies
- Headers: `<random>`, `<testsuite_hooks.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++11 } }`; `{ dg-require-cstdint "" }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `26.4.8.3.1 Class template poisson_distribution [rand.dist.pois.poisson]`; `26.4.2.4 Concept RandomNumberDistribution [rand.concept.dist]`.
- It integrates with the libstdc++ testsuite harness through `VERIFY`, so failures report as standard DejaGNU runtime errors.

## Risks
- The test is intentionally narrow: it catches one constructor, operator, or regression path, but not the entire state space of the random component.

## Test/Build Signals
- primary mode: `run`, language target: `C++11`.
- Concrete signal sources: 5 `VERIFY` checks.
- Notable build constraints: `{ dg-require-cstdint "" }`.
