# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.arguments/format.args/ctad.compile.pass.cpp

## Purpose
This compile-only test verifies class template argument deduction for `std::basic_format_args` from a format argument store.

## Important APIs/Data Structures
The tested deduction guide maps `format-arg-store<Context, Args...>` to `basic_format_args<Context>`. The concrete calls use `std::make_format_args` and conditionally `std::make_wformat_args`.

## Control Flow
Inside `test()`, static assertions compare the deduced type of `std::basic_format_args(std::make_format_args(i))` with `std::basic_format_args<std::format_context>`, and similarly for `wformat_context` when wide characters are available.

## Dependencies
The file includes `<concepts>`, `<format>`, and `test_macros.h`. It is unsupported before C++20.

## Integration Points
The deduction guide supports concise construction of `basic_format_args` from the standard store factories, which many tests and user code rely on.

## Risks
Deduction-guide regressions can force explicit template arguments even though the underlying store remains correct. Wide-character coverage is conditional on platform support.

## Test/Build Signals
Success is clean compilation. Static assertion failure identifies a CTAD mismatch for narrow or wide format arguments.
