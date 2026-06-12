# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/extreme_value_distribution/operators/equal.cc

## Purpose
- This run-time test checks `operator==` for `std::extreme_value_distribution`. It verifies that equivalent objects compare equal before and after representative state changes.

## Important APIs/Data Structures
- `std::extreme_value_distribution` is the primary type under test.
- Harness helpers: `VERIFY` assertions from `testsuite_hooks.h`.

## Control Flow
- The test logic is organized into `test01`.
- Observed runtime assertions include: `v == w`; `!(u == v)`.

## Dependencies
- Headers: `<random>`, `<testsuite_hooks.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++11 } }`; `{ dg-require-cstdint "" }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `26.5.8.3.5 Class template extreme_value_distribution [rand.dist.pois.extreme]`.
- It integrates with the libstdc++ testsuite harness through `VERIFY`, so failures report as standard DejaGNU runtime errors.

## Risks
- Equality coverage is narrow and representative, not exhaustive across every reachable engine or distribution state.

## Test/Build Signals
- primary mode: `run`, language target: `C++11`.
- Concrete signal sources: 2 `VERIFY` checks.
- Notable build constraints: `{ dg-require-cstdint "" }`.
