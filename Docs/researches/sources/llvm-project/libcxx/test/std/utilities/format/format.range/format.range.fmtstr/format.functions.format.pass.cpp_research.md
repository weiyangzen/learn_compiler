# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.range/format.range.fmtstr/format.functions.format.pass.cpp

## Purpose
Runs the string/debug-string range-formatting matrix through compile-time checked `std::format`.

## Important APIs and Data Structures
Defines a `test` lambda accepting `test_format_string<CharT, Args...>` and forwarding to `std::format`. The `test_exception` callback is intentionally inert because invalid literal format strings are rejected during constant evaluation after P2216.

## Control Flow
`main` calls `format_tests` for `char` and optionally `wchar_t`; each shared case is instantiated through `std::format`, so valid format strings must satisfy compile-time checking.

## Dependencies
Uses `<format>` and small containers or string views through `format.functions.tests.h`, with libc++ helpers `format.functions.common.h`, `make_string.h`, `platform_support.h`, `test_format_string.h`, `test_format_context.h`, `assert_macros.h`, `concat_macros.h`, and `test_macros.h` depending on the driver.

## Integration Points
These sources specialize and exercise `std::format_kind` for custom range wrappers whose `range_format` is `string` or `debug_string`. They integrate the C++23 range default formatter with normal `std::format`, runtime `std::vformat`, direct `formatter::parse`, and direct `formatter::format` entry points.

## Risks
String-like range formatting must preserve string versus debug-string behavior, escaping rules, char-type constraints, and compile-time versus runtime error behavior. A change that treats these wrappers as ordinary sequence ranges would produce bracketed output and break the intended standard dispatch.

## Test and Build Signals
The tests are C++23-only; some drivers XFAIL for missing LLVM libc support or floating-point `to_chars`. Success is shown by exact output comparisons, validated `std::format_error` paths in `vformat`, `static_assert(test())` for parse tests, and separate `char`/`wchar_t` coverage.
