# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.moneypunct.byname/frac_digits.pass.cpp

## Purpose

This file checks how many fractional monetary digits named locales expose.

## Important APIs/Data Structures

The focal API is `std::moneypunct_byname<charT, International>::frac_digits()`. The file defines small public derived facet classes for `char` national, `char` international, and, when enabled, `wchar_t` national/international specializations so protected facet construction can be exercised directly.

## Control Flow

`main` constructs byname facets for the C locale and for en_US, fr_FR, ru_RU, and zh_CN UTF-8 locales, then asserts the returned `frac_digits` data for national and international modes. The C locale returns zero fractional digits. en_US, fr_FR, ru_RU, and zh_CN return two fractional digits for both national and international, char and wchar_t facets.
## Dependencies

The test depends on named platform locales, `<locale>`, `<cassert>`, `test_macros.h`, `platform_support.h`, and in some cases `locale_helpers.h` for platform-normalized monetary data. Direct includes are <locale>, <limits>, <cassert>, "test_macros.h", "platform_support.h" // locale name macros. Lit/build annotations: REQUIRES: locale.en_US.UTF-8; REQUIRES: locale.fr_FR.UTF-8; REQUIRES: locale.ru_RU.UTF-8; REQUIRES: locale.zh_CN.UTF-8

## Integration Points

This is direct coverage for named monetary punctuation facets. `money_get` and `money_put` consume the same values when parsing or formatting localized currency.

## Risks

This is simple but locale-dependent; failures usually point to missing locale data, incorrect LC_MONETARY extraction, or an unexpected platform locale definition.

## Test/Build Signals

A passing run requires all named locale features declared by the file, honors any XFAIL annotations, and matches every narrow and wide assertion for both national and international facets.
