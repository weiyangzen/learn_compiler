# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/philox_engine/operators/equal.cc

## Purpose
- This run-time test checks `operator==` for `std::philox_engine`. It verifies that equivalent objects compare equal before and after representative state changes.

## Important APIs/Data Structures
- `std::philox_engine` is the primary type under test.
- Key member calls exercised: `discard()`.
- Harness helpers: `VERIFY` assertions from `testsuite_hooks.h`.

## Control Flow
- `main` delegates to `test01` to keep the test logic isolated.
- Observed runtime assertions include: `x == y`; `x == y`; `x != y`.

## Dependencies
- Headers: `<random>`, `<testsuite_hooks.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++26 } }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `N5014 29.5.4.5 Class Template philox_engine`.
- It integrates with the libstdc++ testsuite harness through `VERIFY`, so failures report as standard DejaGNU runtime errors.

## Risks
- Equality coverage is narrow and representative, not exhaustive across every reachable engine or distribution state.

## Test/Build Signals
- primary mode: `run`, language target: `C++26`.
- Concrete signal sources: 4 `VERIFY` checks.
