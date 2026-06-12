# Research: sources/gcc/libstdc++-v3/testsuite/20_util/expected/illformed_neg.cc

## Purpose
Validates std::expected intentional ill-formed or rejected usage in the libstdc++ testsuite using run-time and compile-time assertions.

## Important APIs/Data Structures
Primary surface area comes from `expected` and standard entities such as `expected`, `unexpected`, `unexpect`, `in_place_t`, `unexpect_t`, `in_place`. Local helper routines or test entry points include `test_unexpected`, `test_expected_value`, `test_expected_error`.

## Control Flow
This is an intentionally ill-formed compile test. The body instantiates or invokes the target API in a forbidden way, and the expected control path is compiler rejection at the marked `dg-error` sites rather than runtime execution.

## Dependencies
Direct header dependencies are `expected`.

## Integration Points
The test integrates directly with `expected` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It also exercises the `void` specialization, `std::unexpected`, and the error-path object model when present in the file.

## Risks
Diagnostic-based expectations can be brittle because parser wording and instantiation backtraces change more easily than semantics. `std::expected` has many overload participation rules, and a single file usually covers only one slice such as constructors, observers, or comparison constraints.

## Test/Build Signals
assertion counts: 0 `static_assert`, 0 `VERIFY`, 25 expected errors, 0 expected warnings, 0 preprocessor `#error` guards.
