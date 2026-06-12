# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function/invoke/forwarding.cc

## Purpose
Validates std::function scenario `forwarding` in the libstdc++ testsuite using run-time and compile-time assertions.

## Important APIs/Data Structures
Primary surface area comes from `functional`, `testsuite_hooks.h` and standard entities such as `function`. Local data carriers and probe types include `Counted`. Local helper routines or test entry points include `Counted`, `func`, `test01`, `test02`, `main`.

## Control Flow
`main` drives `test01`, `test02`. Those helpers build local probe types, perform 2 `VERIFY` checks and 0 `static_assert` checks, and finish by returning normally only when the observed library behavior matches the expectation.

## Dependencies
Direct header dependencies are `functional`, `testsuite_hooks.h`. The test harness contribution comes from `VERIFY` from `testsuite_hooks.h`.

## Integration Points
The test integrates directly with `functional` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. The checks touch both the public wrapper API and implementation-sensitive corners such as RTTI-free `target` access, SBO-sensitive moves, or deduction guides when present.

## Risks
The runtime checks are intentionally narrow and focus on representative transitions, so untested overload sets or edge encodings could still regress. Many `std::function` regressions are representation-sensitive, so tests like this can miss allocator, SBO-size, or cross-translation-unit issues.

## Test/Build Signals
assertion counts: 0 `static_assert`, 2 `VERIFY`, 0 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
