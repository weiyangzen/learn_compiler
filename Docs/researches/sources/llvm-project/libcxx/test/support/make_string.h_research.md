# Research: sources/llvm-project/libcxx/test/support/make_string.h

## Purpose
Provides macros and a carrier type for turning an ordinary narrow literal into equivalent literals, strings, or string views for multiple character types.

## Important APIs/Data Structures
Key APIs are `MKSTR`, `MKSTR_LEN`, `MAKE_CSTRING`, `MAKE_STRING`, `MAKE_STRING_VIEW`, and `MultiStringType`. `MultiStringType` stores pointers and lengths for `char`, optional `wchar_t`, optional `char8_t`, and C++11 `char16_t`/`char32_t`.

## Control Flow
Preprocessor gates build only the literal variants supported by the active language mode and target. `as_ptr` and `length` overload on a null pointer of the requested character type.

## Dependencies
Depends on `test_macros.h`, `<string>`, and `<string_view>`.

## Integration Points
Used by generic string, format, locale, and char-traits tests to avoid writing each literal in every encoding manually.

## Risks
Inputs are expected to be valid ASCII/UTF-compatible literals. Conditional implicit conversions can mask overload issues in tests.

## Test/Build Signals
The paired `make_string_header.pass.cpp` checks representative printable ASCII conversion across supported character types.
