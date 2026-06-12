# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/philox_engine/operators/counter_carry.cc

## Purpose
- This run-time test verifies counter carry propagation in `std::philox_engine`. It checks that discarding a full output block increments multiword counters exactly as the C++26 philox specification requires.

## Important APIs/Data Structures
- `std::philox_engine` is the primary type under test.
- Nested standard types referenced: `result_type`.
- Key member calls exercised: `set_counter()`, `discard()`, `max()`.
- Harness helpers: `VERIFY` assertions from `testsuite_hooks.h`.
- Supporting types appearing in the test body: `std::array`.

## Control Flow
- Observed runtime assertions include: `eng_a() == eng_b()`.

## Dependencies
- Headers: `<random>`, `<array>`, `<testsuite_hooks.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++26 } }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `N5014 29.5.4.5 Class Template philox_engine`.
- It integrates with the libstdc++ testsuite harness through `VERIFY`, so failures report as standard DejaGNU runtime errors.

## Risks
- The test is intentionally narrow: it catches one constructor, operator, or regression path, but not the entire state space of the random component.

## Test/Build Signals
- primary mode: `run`, language target: `C++26`.
- Concrete signal sources: 1 `VERIFY` checks.
