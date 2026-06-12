# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.moneypunct/types.pass.cpp

## Purpose

This file verifies the compile-time type surface of `std::moneypunct<charT, International>`.

## Important APIs/Data Structures

It checks inheritance from `std::locale::facet` and `std::money_base`, the `char_type` and `string_type` aliases, and the static `intl` member for both `International == false` and `International == true`.

## Control Flow

`main` performs `static_assert` checks for the char specialization and repeats them for wchar_t when wide characters are available. A tiny `test` template ODR-uses the `intl` static member to ensure it is usable in an expression context.
## Dependencies

The test depends on `<locale>`, `<type_traits>`, and `test_macros.h` for the wide-character guard. Direct includes are <locale>, <type_traits>, "test_macros.h". Lit/build annotations: No explicit lit feature or XFAIL annotations.

## Integration Points

This is compile-time conformance coverage for code that names moneypunct nested aliases or relies on its base classes and `intl` tag.

## Risks

Alias or inheritance regressions would break template code even if runtime formatting still worked.

## Test/Build Signals

The build is the signal: all `static_assert` checks must pass for char and for wchar_t unless `TEST_HAS_NO_WIDE_CHARACTERS` disables that half.
