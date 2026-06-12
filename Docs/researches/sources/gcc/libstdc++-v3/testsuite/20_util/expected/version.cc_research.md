# Research: sources/gcc/libstdc++-v3/testsuite/20_util/expected/version.cc

## Purpose
Validates std::expected feature-test macro exposure in the libstdc++ testsuite using run-time and compile-time assertions.

## Important APIs/Data Structures
Primary surface area comes from `version`, `expected` and standard entities such as none. Feature or ABI macros referenced directly include `__cpp_lib_expected`, `__cpp_lib_freestanding_expected`, `__cplusplus`, `_GLIBCXX_USE_CXX11_ABI`, `__cpp_lib_constexpr_exceptions`.

## Control Flow
Control flow is minimal and test-oriented: the file sets up probe declarations, invokes the target API, and relies on compile-time assertions, diagnostics, or simple execution to determine success.

## Dependencies
Direct header dependencies are `version`, `expected`.

## Integration Points
The test integrates directly with `version` as shipped by libstdc++, rather than an internal implementation header. It acts as a contract check between the public standard-library surface and the DejaGNU testsuite. It also exercises the `void` specialization, `std::unexpected`, and the error-path object model when present in the file.

## Risks
`std::expected` has many overload participation rules, and a single file usually covers only one slice such as constructors, observers, or comparison constraints.

## Test/Build Signals
assertion counts: 0 `static_assert`, 0 `VERIFY`, 0 expected errors, 0 expected warnings, 8 preprocessor `#error` guards.
