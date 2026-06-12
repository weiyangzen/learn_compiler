# Research: sources/llvm-project/libcxx/test/std/localization/locale.stdcvt/codecvt_utf8_utf16_max_length.pass.cpp

## Purpose
Checks `std::codecvt_utf8_utf16::max_length()` with and without UTF-8 header consumption.

## Important APIs/Data Structures
- `std::codecvt_utf8_utf16<wchar_t>`, `char16_t`, and `char32_t` specializations.
- `max_length()` for default and `consume_header` modes.

## Control Flow
- Constructs each specialization and asserts max length 4 without BOM and 7 with consume-header mode.

## Dependencies
- Depends on `<codecvt>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Supplies buffer sizing guarantees for the UTF-8/UTF-16 bridge facet.

## Risks
- BOM-aware max length is easy to undercount.

## Test/Build Signals
- Lit/build directives in the file: ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS -D_LIBCPP_ENABLE_CXX26_REMOVED_CODECVT.
- Primary compile dependencies/imports: <codecvt>, <cassert>, "test_macros.h".
- Runtime assertions cover all enabled element types.
