# Research: sources/gcc/libstdc++-v3/testsuite/20_util/expected/swap.cc

## Purpose
Validates std::expected swap behavior across value and error states in the libstdc++ testsuite using run-time and compile-time assertions. It concentrates on the value/error state API around `value`, `error`, `has_value`.

## Important APIs/Data Structures
Primary surface area comes from `expected`, `testsuite_hooks.h` and standard entities such as `expected`, `unexpect`, `is_swappable_v`. Local data carriers and probe types include `NonTrivial`, `A`. Local helper routines or test entry points include `NonTrivial`, `test_swap_obj`, `test_swap_void`, `main`.

## Control Flow
`main` drives `test_swap_obj`, `test_swap_void`. Those helpers build local probe types, perform 60 `VERIFY` checks and 7 `static_assert` checks, and finish by returning normally only when the observed library behavior matches the expectation.

## Dependencies
Direct header dependencies are `expected`, `testsuite_hooks.h`. The test harness contribution comes from `VERIFY` from `testsuite_hooks.h`.

## Integration Points
The test integrates directly with `expected` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It also exercises the `void` specialization, `std::unexpected`, and the error-path object model when present in the file.

## Risks
The runtime checks are intentionally narrow and focus on representative transitions, so untested overload sets or edge encodings could still regress. `std::expected` has many overload participation rules, and a single file usually covers only one slice such as constructors, observers, or comparison constraints.

## Test/Build Signals
assertion counts: 7 `static_assert`, 60 `VERIFY`, 0 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
