# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function/cons/non_copyconstructible.cc

## Purpose
Validates std::function scenario `non_copyconstructible` in the libstdc++ testsuite using run-time and compile-time assertions.

## Important APIs/Data Structures
Primary surface area comes from `functional` and standard entities such as `function`. Local data carriers and probe types include `A`. Local helper routines or test entry points include `A`, `operator`, `main`.

## Control Flow
`main` drives the test helpers. Those helpers build local probe types, perform 0 `VERIFY` checks and 0 `static_assert` checks, and finish by returning normally only when the observed library behavior matches the expectation.

## Dependencies
Direct header dependencies are `functional`.

## Integration Points
The test integrates directly with `functional` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. The checks touch both the public wrapper API and implementation-sensitive corners such as RTTI-free `target` access, SBO-sensitive moves, or deduction guides when present.

## Risks
Many `std::function` regressions are representation-sensitive, so tests like this can miss allocator, SBO-size, or cross-translation-unit issues.

## Test/Build Signals
assertion counts: 0 `static_assert`, 0 `VERIFY`, 0 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
