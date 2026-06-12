# Research: sources/llvm-project/libcxx/test/std/localization/locale.stdcvt/codecvt_utf8_utf16_unshift.pass.cpp

## Purpose
Verifies `codecvt_utf8_utf16::unshift` reports no conversion shift sequence.

## Important APIs/Data Structures
- `std::codecvt_utf8_utf16` specializations for wide, `char16_t`, and `char32_t` where enabled.
- `unshift(state, to, to_end, to_next)` and `std::codecvt_base::noconv`.

## Control Flow
- Each block creates a zeroed output buffer and `mbstate_t`, calls `unshift`, and asserts `noconv`.

## Dependencies
- Depends on `<codecvt>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Confirms these Unicode encodings do not need terminal shift-state bytes in stream conversions.

## Risks
- Incorrect shift handling could cause stream adapters to emit spurious bytes at flush/destruction.

## Test/Build Signals
- Lit/build directives in the file: ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS -D_LIBCPP_ENABLE_CXX26_REMOVED_CODECVT.
- Primary compile dependencies/imports: <codecvt>, <cassert>, "test_macros.h".
- Runtime assertions cover all enabled element types.
