# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.parse.ctx/advance_to.pass.cpp

## Purpose
This test validates `basic_format_parse_context::advance_to(const_iterator)` in runtime and constant-evaluation contexts.

## Important APIs/Data Structures
The central type is `std::basic_format_parse_context<CharT>`. The tested API is `advance_to`, with `begin()` and `end()` used to verify cursor movement.

## Control Flow
For each character type, the helper constructs contexts from a C string and a `basic_string_view`, advances one position at a time, and verifies `begin()` points to the expected address until it reaches `end()`. `main()` runs the test and `static_assert(test())`.

## Dependencies
The file includes `<format>`, `<cassert>`, `<string_view>`, and `test_macros.h`. It is unsupported before C++20.

## Integration Points
Formatter `parse` functions advance parse contexts as they consume format specs. Correct cursor movement is foundational for all formatter parsers.

## Risks
Iterator/address assumptions can differ between string literals and string views. Constexpr behavior must match runtime behavior for compile-time format string validation.

## Test/Build Signals
Success is runtime assertion success plus `static_assert(test())` for `char`, optional `wchar_t`/`char8_t`, `char16_t`, and `char32_t`.
