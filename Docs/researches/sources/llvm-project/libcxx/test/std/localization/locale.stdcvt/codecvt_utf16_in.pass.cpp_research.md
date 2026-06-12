# Research: sources/llvm-project/libcxx/test/std/localization/locale.stdcvt/codecvt_utf16_in.pass.cpp

## Purpose
Exercises `std::codecvt_utf16::in` converting UTF-16 byte sequences into `char32_t` and `char16_t` code units under endian, BOM, and max-code constraints.

## Important APIs/Data Structures
- `std::codecvt_utf16<Elem, Maxcode, Mode>::in`.
- `std::codecvt_base::result`, `std::mbstate_t`, `from_next`, and `to_next` pointer outputs.

## Control Flow
- Runs repeated blocks with big-endian default, `little_endian`, `consume_header`, and combined modes.
- Asserts successful decoding of surrogate pairs and BMP values, and `error` when `Maxcode` is too small or a `char16_t` target cannot accept a surrogate-pair scalar as one element.

## Dependencies
- Depends on `<codecvt>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Directly probes the low-level facet used by higher-level `wbuffer_convert` and `wstring_convert` wrappers.

## Risks
- Pointer advancement on errors and BOM handling are fragile and critical for restartable conversions.

## Test/Build Signals
- Lit/build directives in the file: ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS -D_LIBCPP_ENABLE_CXX26_REMOVED_CODECVT.
- Primary compile dependencies/imports: <codecvt>, <cassert>, "test_macros.h".
- Runtime assertions validate result codes, pointer movement, and decoded values.
