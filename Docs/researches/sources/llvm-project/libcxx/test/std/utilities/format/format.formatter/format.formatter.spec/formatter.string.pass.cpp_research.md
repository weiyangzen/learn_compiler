# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.formatter.spec/formatter.string.pass.cpp

## Purpose
This test validates formatter specializations for `std::basic_string` and `std::basic_string_view`.

## Important APIs/Data Structures
The tested types are `std::formatter<basic_string<CharT>, CharT>` and `std::formatter<basic_string_view<CharT>, CharT>`. It checks parse/format, alignment, fill, width, precision, embedded NUL preservation for strings, and C++23 debug-format state.

## Control Flow
Helpers instantiate the formatter, parse specs with and without a trailing `}`, format through a back-insert context, and compare the result. The matrix covers plain strings, strings containing embedded NULs, `world`/`universe` alignment and truncation cases, and debug-state toggling in newer language modes.

## Dependencies
It includes `<format>`, `<cassert>`, `<concepts>`, `<iterator>`, `<memory>`, `<type_traits>`, plus `make_string.h`, `test_format_context.h`, and `test_macros.h`.

## Integration Points
String formatter behavior underlies C-string, char-array, and many range formatting outputs. It is a core formatter specialization in `<format>`.

## Risks
Precision counts code units in these tests; future Unicode/grapheme behavior changes would need explicit updates. Embedded NULs must be preserved for `basic_string` rather than treated as C strings.

## Test/Build Signals
Success is runtime assertion success for `char` and optional `wchar_t`, plus C++23 constexpr debug-state checks.
