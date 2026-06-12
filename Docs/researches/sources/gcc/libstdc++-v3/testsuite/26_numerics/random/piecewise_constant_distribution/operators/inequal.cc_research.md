# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/piecewise_constant_distribution/operators/inequal.cc

## Purpose
- This run-time test checks `operator!=` for `std::piecewise_constant_distribution`. It exists to ensure distinct parameter or engine states are observable through the inequality operator.

## Important APIs/Data Structures
- `std::piecewise_constant_distribution` is the primary type under test.
- Key member calls exercised: `begin()`, `end()`.
- Harness helpers: `VERIFY` assertions from `testsuite_hooks.h`.
- Supporting types appearing in the test body: `std::vector`.

## Control Flow
- The test logic is organized into `test01`.
- Observed runtime assertions include: `u != v`; `!(v != w)`.

## Dependencies
- Headers: `<random>`, `<testsuite_hooks.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++11 } }`; `{ dg-require-cstdint "" }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `26.5.8.5.2 Class template piecewise_constant_distribution`.
- It integrates with the libstdc++ testsuite harness through `VERIFY`, so failures report as standard DejaGNU runtime errors.

## Risks
- Equality coverage is narrow and representative, not exhaustive across every reachable engine or distribution state.

## Test/Build Signals
- primary mode: `run`, language target: `C++11`.
- Concrete signal sources: 2 `VERIFY` checks.
- Notable build constraints: `{ dg-require-cstdint "" }`.
