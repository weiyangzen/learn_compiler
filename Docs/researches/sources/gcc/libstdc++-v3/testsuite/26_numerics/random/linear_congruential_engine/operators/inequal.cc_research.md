# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/linear_congruential_engine/operators/inequal.cc

## Purpose
- This run-time test checks `operator!=` for `std::linear_congruential_engine`. It exists to ensure distinct parameter or engine states are observable through the inequality operator.

## Important APIs/Data Structures
- `std::linear_congruential_engine` is the primary type under test.
- Harness helpers: `VERIFY` assertions from `testsuite_hooks.h`.
- Supporting types appearing in the test body: `std::minstd_rand0`.

## Control Flow
- The test logic is organized into `test01`.
- Observed runtime assertions include: `a != c`; `!(a != b)`.

## Dependencies
- Headers: `<random>`, `<testsuite_hooks.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++11 } }`; `{ dg-require-cstdint "" }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `26.5.3.1 class template linear_congruential_engine [rand.eng.lcong]`.
- It integrates with the libstdc++ testsuite harness through `VERIFY`, so failures report as standard DejaGNU runtime errors.

## Risks
- Equality coverage is narrow and representative, not exhaustive across every reachable engine or distribution state.

## Test/Build Signals
- primary mode: `run`, language target: `C++11`.
- Concrete signal sources: 2 `VERIFY` checks.
- Notable build constraints: `{ dg-require-cstdint "" }`.
