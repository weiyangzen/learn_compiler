# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.range/format.range.fmtset/format.functions.vformat.pass.cpp

## Purpose
Runs the shared set-formatting matrix through runtime `std::vformat` for both narrow and wide format strings.

## Important APIs and Data Structures
Defines a `test` lambda that calls `std::vformat(fmt, std::make_format_args<context_t<CharT>>(args...))` and a `test_exception` lambda that validates `std::format_error` and libc++'s expected diagnostic text.

## Control Flow
`main` invokes `format_tests<char>` and, when available, `format_tests<wchar_t>`. All substantive cases come from the included header; this file supplies the runtime formatting API and exception-observation path.

## Dependencies
Includes standard `<format>` support plus set containers, tuple/pair or helper headers as needed. The shared tests depend on libc++ test helpers such as `format.functions.common.h`, `make_string.h`, `platform_support.h`, `test_macros.h`, `assert_macros.h`, `concat_macros.h`, and `test_format_context.h` in the listed drivers.

## Integration Points
These files validate libc++'s C++23 `range-default-formatter<range_format::set, R, charT>` path and the public `std::formatter` specialization selected for set-like ranges. They connect the parser, underlying element formatter propagation, locale-sensitive formatting hooks, and both `char` and `wchar_t` format contexts.

## Risks
Set formatting is sensitive to ordering, bracket/separator defaults, propagation of parsed element specs, and exact `format_error::what()` text in libc++ tests. Regressions can also hide behind `std::format` compile-time checking, so `vformat` coverage remains important for invalid runtime format strings.

## Test and Build Signals
The tests are unsupported before C++23 and carry `GCC-ALWAYS_INLINE-FIXME`; format-function drivers also XFAIL when floating-point `to_chars` or LLVM libc temporary-file support is unavailable. Passing signals include runtime assertions, exception validation, and wide-character runs when enabled.
