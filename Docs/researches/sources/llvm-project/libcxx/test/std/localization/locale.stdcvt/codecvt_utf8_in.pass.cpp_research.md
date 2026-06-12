# Research: sources/llvm-project/libcxx/test/std/localization/locale.stdcvt/codecvt_utf8_in.pass.cpp

## Purpose
Exercises `std::codecvt_utf8::in` converting UTF-8 byte sequences into `char32_t` and `char16_t` internal values.

## Important APIs/Data Structures
- `std::codecvt_utf8<Elem, Maxcode, Mode>::in` with default, max-code-limited, and `consume_header` modes.
- `std::codecvt_base::result`, `std::mbstate_t`, and pointer outputs.

## Control Flow
- Decodes 4-byte, 3-byte, 2-byte, and 1-byte UTF-8 sequences, including BOM-prefixed input for consume-header mode.
- Asserts errors for code points above `Maxcode` and successful BMP/ASCII conversions.

## Dependencies
- Depends on `<codecvt>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Covers inbound UTF-8 behavior that higher-level locale conversion wrappers depend on.

## Risks
- Max-code rejection and `from_next`/`to_next` behavior on errors are sensitive interoperability points.

## Test/Build Signals
- Lit/build directives in the file: ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS -D_LIBCPP_ENABLE_CXX26_REMOVED_CODECVT.
- Primary compile dependencies/imports: <codecvt>, <cassert>, "test_macros.h".
- Runtime assertions validate decoded values and pointer movement.
