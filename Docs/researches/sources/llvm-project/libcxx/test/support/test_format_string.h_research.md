# Research: sources/llvm-project/libcxx/test/support/test_format_string.h

## Purpose
Defines a portable test alias for format-string types across C++20, C++23, libc++, and MSVC STL.

## Important APIs/Data Structures
`test_format_string<CharT, Args...>` aliases either `std::format_string<Args...>` or `std::wformat_string<Args...>` depending on character type and wide-character support.

## Control Flow
Preprocessor checks require C++20. The alias is available in C++23 or when libc++/MSVC provide `basic_format_string`-style extensions in C++20; otherwise the file errors for vendor implementation.

## Dependencies
Includes `<concepts>`, `<format>`, `<type_traits>`, and `test_macros.h`.

## Integration Points
Format tests use this alias in templated test functions where directly naming `std::basic_format_string<CharT, Args...>` is not portable across modes.

## Risks
Depends on vendor extension availability in C++20. Wide-character-disabled builds collapse to narrow format strings.

## Test/Build Signals
Compilation of format tests confirms the alias matches the active standard library’s format-string API.
