# Research: sources/gcc/libstdc++-v3/testsuite/20_util/expected/monadic.cc

## Purpose
Validates std::expected monadic adapter behavior in the libstdc++ testsuite using run-time and compile-time assertions. It concentrates on the value/error state API around `value`, `error`, `has_value`, `and_then`, `or_else`.

## Important APIs/Data Structures
Primary surface area comes from `expected`, `string_view`, `testsuite_hooks.h` and standard entities such as `expected`, `unexpected`, `unexpect`, `move`, `is_same_v`, `string_view`. Local data carriers and probe types include `NonCopyable`. Local helper routines or test entry points include `test_and_then`, `test_or_else`, `test_transform`, `test_transform_error`, `test_temporary_materialization`, `NonCopyable`, `main`.

## Control Flow
`main` drives `test_and_then`, `test_or_else`, `test_transform`, `test_transform_error`, `test_temporary_materialization`. Those helpers build local probe types, perform 84 `VERIFY` checks and 29 `static_assert` checks, and finish by returning normally only when the observed library behavior matches the expectation.

## Dependencies
Direct header dependencies are `expected`, `string_view`, `testsuite_hooks.h`. The test harness contribution comes from `VERIFY` from `testsuite_hooks.h`.

## Integration Points
The test integrates directly with `expected` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It also exercises the `void` specialization, `std::unexpected`, and the error-path object model when present in the file.

## Risks
The runtime checks are intentionally narrow and focus on representative transitions, so untested overload sets or edge encodings could still regress. `std::expected` has many overload participation rules, and a single file usually covers only one slice such as constructors, observers, or comparison constraints.

## Test/Build Signals
assertion counts: 29 `static_assert`, 84 `VERIFY`, 0 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
