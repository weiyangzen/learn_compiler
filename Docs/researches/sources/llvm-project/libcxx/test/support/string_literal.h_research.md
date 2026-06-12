# Research: sources/llvm-project/libcxx/test/support/string_literal.h

## Purpose
Transfers a narrow string literal into a compile-time object so format-string tests can retain literal-ness for validation.

## Important APIs/Data Structures
In C++20 and later, `string_literal<N>` stores `char data_` and optional `wchar_t wdata_`, provides a consteval constructor, and exposes `sv<CharT>()`.

## Control Flow
The constructor copies the source literal into both narrow and wide storage. `sv` returns a `std::basic_string_view` selecting storage by `CharT`.

## Dependencies
Uses `test_macros.h`, `<algorithm>`, `<concepts>`, and `<string_view>`.

## Integration Points
Format tests use it where `MAKE_STRING` would decay a literal to a pointer and lose compile-time format checking.

## Risks
It assumes `wchar_t` can be initialized from `char`. The helper is unavailable before C++20 and when wide characters are disabled for wide storage.

## Test/Build Signals
Compile-time construction and format-string validation in consuming tests are the expected signals.
