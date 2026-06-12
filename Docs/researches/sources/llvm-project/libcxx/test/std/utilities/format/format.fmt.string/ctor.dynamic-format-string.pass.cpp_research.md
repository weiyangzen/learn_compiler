# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.fmt.string/ctor.dynamic-format-string.pass.cpp

## Purpose
This C++26 test verifies construction of `std::basic_format_string` from `std::dynamic_format`. Dynamic format strings intentionally bypass compile-time validation and preserve the supplied string view.

## Important APIs/Data Structures
The tested APIs are `std::dynamic_format`, `std::format_string<>`, `std::wformat_string<>`, and `basic_format_string::get()`. It checks `noexcept` construction from `dynamic-format-string`.

## Control Flow
`main()` statically checks `noexcept` for narrow and optional wide dynamic-format construction. It then constructs format-string objects from deliberately invalid format syntax and asserts `get()` returns the original contents.

## Dependencies
The file includes `<format>`, `<cassert>`, and `test_macros.h`. It is C++26-only and conditionally skips wide-character checks.

## Integration Points
This constructor is used by dynamic-format overloads in formatting functions. It separates runtime format validation from the consteval validation path.

## Risks
Accidentally routing dynamic format strings through compile-time validation would reject valid dynamic use cases. Losing exact string-view contents, including invalid syntax, would break runtime formatting behavior.

## Test/Build Signals
Success is runtime assertion success and `noexcept` static checks. The invalid string `}{invalid format string}{` must be stored rather than diagnosed at construction.
