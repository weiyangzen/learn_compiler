# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/piecewise_constant_distribution/cons/range.cc

## Purpose
- This run-time test verifies the iterator-range constructor for `std::piecewise_constant_distribution`. The file ensures the template accepts range input and stores the resulting parameters in standard-conforming form.

## Important APIs/Data Structures
- `std::piecewise_constant_distribution` is the primary type under test.
- Key member calls exercised: `begin()`, `end()`, `intervals()`, `densities()`, `size()`.
- Harness helpers: `VERIFY` assertions from `testsuite_hooks.h`, iterator test wrappers from `testsuite_iterators.h`.
- Supporting types appearing in the test body: `std::vector`.

## Control Flow
- Observed runtime assertions include: `interval.size() == 6`; `interval[0] == 0.0`; `interval[5] == 5.0`.

## Dependencies
- Headers: `<random>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++11 } }`; `{ dg-require-cstdint "" }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `26.4.8.5.2 Class template piecewise_constant_distribution [rand.dist.samp.pconst]`; `26.4.2.4 Concept RandomNumberDistribution [rand.concept.dist]`.
- It integrates with the libstdc++ testsuite harness through `VERIFY`, so failures report as standard DejaGNU runtime errors.

## Risks
- The test is intentionally narrow: it catches one constructor, operator, or regression path, but not the entire state space of the random component.

## Test/Build Signals
- primary mode: `run`, language target: `C++11`.
- Concrete signal sources: 5 `VERIFY` checks.
- Notable build constraints: `{ dg-require-cstdint "" }`.
