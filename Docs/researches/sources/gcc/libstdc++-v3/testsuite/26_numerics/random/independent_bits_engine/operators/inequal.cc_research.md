# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/independent_bits_engine/operators/inequal.cc

## Purpose
- This run-time test checks `operator!=` for `std::independent_bits_engine`. It exists to ensure distinct parameter or engine states are observable through the inequality operator.

## Important APIs/Data Structures
- `std::independent_bits_engine` is the primary type under test.
- Key member calls exercised: `discard()`.
- Harness helpers: `VERIFY` assertions from `testsuite_hooks.h`.

## Control Flow
- The test logic is organized into `test01`.
- Observed runtime assertions include: `!(u != v)`; `!(u != v)`.

## Dependencies
- Headers: `<random>`, `<testsuite_hooks.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++11 } }`; `{ dg-require-cstdint "" }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `26.5.4.2 class template independent_bits_engine [rand.adapt.bits]`.
- It integrates with the libstdc++ testsuite harness through `VERIFY`, so failures report as standard DejaGNU runtime errors.

## Risks
- Equality coverage is narrow and representative, not exhaustive across every reachable engine or distribution state.

## Test/Build Signals
- primary mode: `run`, language target: `C++11`.
- Concrete signal sources: 2 `VERIFY` checks.
- Notable build constraints: `{ dg-require-cstdint "" }`.
