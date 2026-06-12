# Research: sources/gcc/libstdc++-v3/testsuite/20_util/expected/bad.cc

## Purpose
Validates std::expected exception wrapper construction and noexcept guarantees in the libstdc++ testsuite using run-time and compile-time assertions. The file is anchored to `LWG 4031. bad_expected_access<void> member functions should be noexcept`.

## Important APIs/Data Structures
Primary surface area comes from `expected` and standard entities such as `bad_expected_access`, `is_nothrow_default_constructible_v`, `is_nothrow_copy_constructible_v`, `is_nothrow_move_constructible_v`, `is_nothrow_copy_assignable_v`, `is_nothrow_move_assignable_v`. Local data carriers and probe types include `E`, `test_type`. Local helper routines or test entry points include `test_pr105146`, `test_lwg4031`.

## Control Flow
The test logic is organized around helpers such as `test_pr105146`, `test_lwg4031`. Depending on the file, those helpers either run under a small `main` wrapper or are instantiated solely for compile-time validation, with `VERIFY`, `static_assert`, or `dg-warning`/`dg-error` directives acting as the pass criteria.

## Dependencies
Direct header dependencies are `expected`.

## Integration Points
The test integrates directly with `expected` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It also exercises the `void` specialization, `std::unexpected`, and the error-path object model when present in the file.

## Risks
`std::expected` has many overload participation rules, and a single file usually covers only one slice such as constructors, observers, or comparison constraints.

## Test/Build Signals
assertion counts: 5 `static_assert`, 0 `VERIFY`, 0 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
