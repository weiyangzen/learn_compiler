# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.range/format.range.fmtstr/format.functions.tests.h

## Purpose
Defines the shared matrix for C++23 range default formatters whose `range_format` is `string` or `debug_string`.

## Important APIs and Data Structures
Defines wrapper types `test_range_format_string<Container>` and `test_range_format_debug_string<Container>` plus `std::format_kind` specializations. Test helpers cover raw string formatting, range string formatting, debug string formatting, debug string ranges, locale-sensitive forms, width/alignment, escaping, and invalid specs.

## Control Flow
`format_tests` calls `test_string`, `test_range_string`, `test_debug_string`, and `test_range_debug_string`; each helper calls the provided output and exception callbacks with representative strings, lists, and arrays.

## Dependencies
Uses `<format>` and small containers or string views through `format.functions.tests.h`, with libc++ helpers `format.functions.common.h`, `make_string.h`, `platform_support.h`, `test_format_string.h`, `test_format_context.h`, `assert_macros.h`, `concat_macros.h`, and `test_macros.h` depending on the driver.

## Integration Points
These sources specialize and exercise `std::format_kind` for custom range wrappers whose `range_format` is `string` or `debug_string`. They integrate the C++23 range default formatter with normal `std::format`, runtime `std::vformat`, direct `formatter::parse`, and direct `formatter::format` entry points.

## Risks
String-like range formatting must preserve string versus debug-string behavior, escaping rules, char-type constraints, and compile-time versus runtime error behavior. A change that treats these wrappers as ordinary sequence ranges would produce bracketed output and break the intended standard dispatch.

## Test and Build Signals
The tests are C++23-only; some drivers XFAIL for missing LLVM libc support or floating-point `to_chars`. Success is shown by exact output comparisons, validated `std::format_error` paths in `vformat`, `static_assert(test())` for parse tests, and separate `char`/`wchar_t` coverage.
