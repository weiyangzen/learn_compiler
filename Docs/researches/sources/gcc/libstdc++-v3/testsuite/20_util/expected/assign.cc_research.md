# Research: sources/gcc/libstdc++-v3/testsuite/20_util/expected/assign.cc

## Purpose
Validates std::expected copy, move, and converting assignment paths in the libstdc++ testsuite using run-time and compile-time assertions. It concentrates on the value/error state API around `value`, `error`, `has_value`, `emplace`.

## Important APIs/Data Structures
Primary surface area comes from `expected`, `type_traits`, `testsuite_hooks.h` and standard entities such as `expected`, `unexpected`, `unexpect`, `move`, `is_constant_evaluated`, `initializer_list`, `in_place`. Local data carriers and probe types include `X`, `CopyThrows`, `MoveThrows`. Local helper routines or test entry points include `reset_dtor_count`, `inc_dtor_count`, `check_dtor_count`, `X`, `test_copy`, `test_converting`, `test_unexpected`, `test_emplace`.

## Control Flow
`main` drives `test_copy`, `test_converting`, `test_unexpected`, `test_emplace`, `test_exception_safety`. Those helpers build local probe types, perform 87 `VERIFY` checks and 4 `static_assert` checks, and finish by returning normally only when the observed library behavior matches the expectation.

## Dependencies
Direct header dependencies are `expected`, `type_traits`, `testsuite_hooks.h`. The test harness contribution comes from `VERIFY` from `testsuite_hooks.h`.

## Integration Points
The test integrates directly with `expected` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It also exercises the `void` specialization, `std::unexpected`, and the error-path object model when present in the file.

## Risks
The runtime checks are intentionally narrow and focus on representative transitions, so untested overload sets or edge encodings could still regress. `std::expected` has many overload participation rules, and a single file usually covers only one slice such as constructors, observers, or comparison constraints.

## Test/Build Signals
assertion counts: 4 `static_assert`, 87 `VERIFY`, 0 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
