# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/linear_congruential_engine/cons/default.cc

## Purpose
- This run-time test checks the default-construction contract for `std::linear_congruential_engine`. It focuses on the post-construction state that libstdc++ exposes before any user-supplied parameters or seeds are applied.

## Important APIs/Data Structures
- `std::linear_congruential_engine` is the primary type under test.
- Key member calls exercised: `min()`, `max()`.
- Harness helpers: `VERIFY` assertions from `testsuite_hooks.h`.

## Control Flow
- The test logic is organized into `test01`.
- Observed runtime assertions include: `x.min() == 1`; `x.max() == 2147483647-1`; `x() == 48271`.

## Dependencies
- Headers: `<random>`, `<testsuite_hooks.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++11 } }`; `{ dg-require-cstdint "" }`.

## Integration Points
- The test is annotated against these standard-facing clauses: `26.4.3.1 class template linear_congruential_engine [rand.eng.lcong]`; `26.4.2.2 Concept RandomNumberEngine [rand.concept.eng]`.
- It integrates with the libstdc++ testsuite harness through `VERIFY`, so failures report as standard DejaGNU runtime errors.

## Risks
- The test is intentionally narrow: it catches one constructor, operator, or regression path, but not the entire state space of the random component.

## Test/Build Signals
- primary mode: `run`, language target: `C++11`.
- Concrete signal sources: 3 `VERIFY` checks.
- Notable build constraints: `{ dg-require-cstdint "" }`.
