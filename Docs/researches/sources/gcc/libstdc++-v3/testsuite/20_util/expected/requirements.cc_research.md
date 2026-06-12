# Research: sources/gcc/libstdc++-v3/testsuite/20_util/expected/requirements.cc

## Purpose
Validates std::expected type requirements and explicit-instantiation coverage in the libstdc++ testsuite using run-time and compile-time assertions.

## Important APIs/Data Structures
Primary surface area comes from `expected`, `type_traits` and standard entities such as `expected`, `is_default_constructible_v`, `is_trivially_destructible_v`, `is_trivially_copy_constructible_v`, `is_copy_constructible_v`, `is_trivially_move_constructible_v`, `is_nothrow_move_constructible_v`, `is_move_constructible_v`. Local data carriers and probe types include `A`, `B`, `C`, `D`, `E`, `F`. Local helper routines or test entry points include `do_checks`, `constexpr`, `check`, `check_all`.

## Control Flow
The file is almost entirely compile-time. It forms candidate types or expressions and lets 79 `static_assert` checks accept or reject the test without a runtime path.

## Dependencies
Direct header dependencies are `expected`, `type_traits`.

## Integration Points
The test integrates directly with `expected` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It also exercises the `void` specialization, `std::unexpected`, and the error-path object model when present in the file.

## Risks
`std::expected` has many overload participation rules, and a single file usually covers only one slice such as constructors, observers, or comparison constraints.

## Test/Build Signals
assertion counts: 79 `static_assert`, 0 `VERIFY`, 0 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
