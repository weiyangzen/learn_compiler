# Research: sources/llvm-project/libcxx/test/std/localization/locale.stdcvt/codecvt_utf8_utf16_always_noconv.pass.cpp

## Purpose
Verifies `codecvt_utf8_utf16` reports `always_noconv() == false` for supported element types.

## Important APIs/Data Structures
- `std::codecvt_utf8_utf16<wchar_t>`, `std::codecvt_utf8_utf16<char16_t>`, and `std::codecvt_utf8_utf16<char32_t>` where enabled.
- `always_noconv()` returning `bool`.

## Control Flow
- Each block constructs a facet instance, calls `always_noconv()`, and asserts false.
- The wide-character block is skipped when wide characters are disabled.

## Dependencies
- Depends on `<codecvt>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Signals to conversion clients that these facets perform real conversions rather than identity copies.

## Risks
- A mistaken `noconv` result could cause stream/string conversion wrappers to bypass required transcoding.

## Test/Build Signals
- Lit/build directives in the file: ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS -D_LIBCPP_ENABLE_CXX26_REMOVED_CODECVT.
- Primary compile dependencies/imports: <codecvt>, <cassert>, "test_macros.h".
- Runtime assertions cover each element type.
