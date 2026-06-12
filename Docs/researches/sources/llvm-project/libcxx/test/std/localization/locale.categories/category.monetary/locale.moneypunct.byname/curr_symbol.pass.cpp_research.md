# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.moneypunct.byname/curr_symbol.pass.cpp

## Purpose

This file checks locale-backed monetary currency symbols for national and international modes across the C, en_US, fr_FR, ru_RU, and zh_CN locales.

## Important APIs/Data Structures

The focal API is `std::moneypunct_byname<charT, International>::curr_symbol()`. The file defines small public derived facet classes for `char` national, `char` international, and, when enabled, `wchar_t` national/international specializations so protected facet construction can be exercised directly.

## Control Flow

`main` constructs byname facets for the C locale and for en_US, fr_FR, ru_RU, and zh_CN UTF-8 locales, then asserts the returned `curr_symbol` data for national and international modes. The C locale is expected to return an empty symbol. en_US returns `$` nationally and `USD` internationally, fr_FR returns euro/EUR spellings, ru_RU uses `LocaleHelpers::currency_symbol_ru_RU()` plus `RUB`, and zh_CN accepts platform differences between yen code points while checking `CNY` internationally.
## Dependencies

The test depends on named platform locales, `<locale>`, `<cassert>`, `test_macros.h`, `platform_support.h`, and in some cases `locale_helpers.h` for platform-normalized monetary data. Direct includes are <locale>, <limits>, <cassert>, "test_macros.h", "locale_helpers.h", "platform_support.h" // locale name macros. Lit/build annotations: XFAIL: netbsd; REQUIRES: locale.en_US.UTF-8; REQUIRES: locale.fr_FR.UTF-8; REQUIRES: locale.ru_RU.UTF-8; REQUIRES: locale.zh_CN.UTF-8

## Integration Points

This is direct coverage for named monetary punctuation facets. `money_get` and `money_put` consume the same values when parsing or formatting localized currency.

## Risks

Currency symbol spellings and trailing spaces vary across C libraries and platforms; the test contains explicit Windows, Apple, and helper-based branches to avoid treating known locale database differences as libc++ regressions.

## Test/Build Signals

A passing run requires all named locale features declared by the file, honors any XFAIL annotations, and matches every narrow and wide assertion for both national and international facets.
