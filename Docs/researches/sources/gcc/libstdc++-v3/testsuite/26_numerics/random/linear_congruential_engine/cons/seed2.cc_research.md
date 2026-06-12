# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/linear_congruential_engine/cons/seed2.cc

## Purpose
- This run-time test verifies reseeding behavior for `std::linear_congruential_engine` through an explicit `seed` call. It checks that resetting from a scalar seed reproduces the documented state transition.

## Important APIs/Data Structures
- `std::linear_congruential_engine` is the primary type under test.

## Control Flow
- The test logic is organized into `test01`.
- Most of the coverage comes from successful compilation of the declared objects and constructor or operator calls.

## Dependencies
- Headers: `<random>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++11 } }`; `{ dg-require-cstdint "" }`.

## Integration Points

## Risks
- The test is intentionally narrow: it catches one constructor, operator, or regression path, but not the entire state space of the random component.

## Test/Build Signals
- primary mode: `run`, language target: `C++11`.
- Notable build constraints: `{ dg-require-cstdint "" }`.
