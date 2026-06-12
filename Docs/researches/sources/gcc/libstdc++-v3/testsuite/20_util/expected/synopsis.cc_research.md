# Research: sources/gcc/libstdc++-v3/testsuite/20_util/expected/synopsis.cc

## Purpose
Validates std::expected header synopsis and declaration shape in the libstdc++ testsuite using run-time and compile-time assertions.

## Important APIs/Data Structures
Primary surface area comes from `expected` and standard entities such as none. Local data carriers and probe types include `E`, `unexpected`, `bad_expected_access`, `unexpect_t`, `T`, `expected`. Feature or ABI macros referenced directly include `__cpp_lib_expected`.

## Control Flow
Control flow is minimal and test-oriented: the file sets up probe declarations, invokes the target API, and relies on compile-time assertions, diagnostics, or simple execution to determine success.

## Dependencies
Direct header dependencies are `expected`.

## Integration Points
The test integrates directly with `expected` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It also exercises the `void` specialization, `std::unexpected`, and the error-path object model when present in the file.

## Risks
`std::expected` has many overload participation rules, and a single file usually covers only one slice such as constructors, observers, or comparison constraints.

## Test/Build Signals
assertion counts: 0 `static_assert`, 0 `VERIFY`, 0 expected errors, 0 expected warnings, 2 preprocessor `#error` guards.
