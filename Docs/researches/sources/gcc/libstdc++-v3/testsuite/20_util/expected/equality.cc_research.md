# Research: sources/gcc/libstdc++-v3/testsuite/20_util/expected/equality.cc

## Purpose
Validates std::expected equality comparisons in the libstdc++ testsuite using run-time and compile-time assertions.

## Important APIs/Data Structures
Primary surface area comes from `expected`, `testsuite_hooks.h` and standard entities such as `expected`, `unexpected`. Local data carriers and probe types include `NotEqCmp`. Local helper routines or test entry points include `requires`, `test_eq`.

## Control Flow
The test logic is organized around helpers such as `test_eq`. Depending on the file, those helpers either run under a small `main` wrapper or are instantiated solely for compile-time validation, with `VERIFY`, `static_assert`, or `dg-warning`/`dg-error` directives acting as the pass criteria.

## Dependencies
Direct header dependencies are `expected`, `testsuite_hooks.h`. The test harness contribution comes from `VERIFY` from `testsuite_hooks.h`.

## Integration Points
The test integrates directly with `expected` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It also exercises the `void` specialization, `std::unexpected`, and the error-path object model when present in the file.

## Risks
The runtime checks are intentionally narrow and focus on representative transitions, so untested overload sets or edge encodings could still regress. `std::expected` has many overload participation rules, and a single file usually covers only one slice such as constructors, observers, or comparison constraints.

## Test/Build Signals
assertion counts: 8 `static_assert`, 27 `VERIFY`, 0 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
