# Research: sources/llvm-project/libcxx/test/std/localization/locale.stdcvt/codecvt_utf8_max_length.pass.cpp

## Purpose
Checks `std::codecvt_utf8::max_length()` for 2-byte and 4-byte internal element widths, with optional BOM consumption.

## Important APIs/Data Structures
- `std::codecvt_utf8<CharT>::max_length()` and `std::codecvt_utf8<CharT, 0xFFFFFFFF, std::consume_header>`.

## Control Flow
- Helper specializations assert 3/6 for 2-byte internal chars and 4/7 for 4-byte internal chars.

## Dependencies
- Depends on `<codecvt>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Constrains maximum external byte count for Unicode conversion buffering.

## Risks
- Header mode adds BOM bytes; missing that distinction can break buffer allocation.

## Test/Build Signals
- Lit/build directives in the file: ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS -D_LIBCPP_ENABLE_CXX26_REMOVED_CODECVT.
- Primary compile dependencies/imports: <codecvt>, <cassert>, "test_macros.h".
- Runtime assertions dispatch through template helpers.
