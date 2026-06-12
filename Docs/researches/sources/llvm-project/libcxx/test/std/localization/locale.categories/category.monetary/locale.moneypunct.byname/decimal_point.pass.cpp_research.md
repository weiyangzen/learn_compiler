# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.moneypunct.byname/decimal_point.pass.cpp

## Purpose

This file checks the locale-backed monetary decimal separator for national and international monetary punctuation facets.

## Important APIs/Data Structures

The focal API is `std::moneypunct_byname<charT, International>::decimal_point()`. The file defines small public derived facet classes for `char` national, `char` international, and, when enabled, `wchar_t` national/international specializations so protected facet construction can be exercised directly.

## Control Flow

`main` constructs byname facets for the C locale and for en_US, fr_FR, ru_RU, and zh_CN UTF-8 locales, then asserts the returned `decimal_point` data for national and international modes. The C locale returns `numeric_limits<charT>::max()`. en_US and zh_CN use `.`, fr_FR uses `,`, and ru_RU uses a separator selected through locale-helper logic so host locale data can be normalized.
## Dependencies

The test depends on named platform locales, `<locale>`, `<cassert>`, `test_macros.h`, `platform_support.h`, and in some cases `locale_helpers.h` for platform-normalized monetary data. Direct includes are <locale>, <limits>, <cassert>, "test_macros.h", "platform_support.h" // locale name macros. Lit/build annotations: REQUIRES: locale.en_US.UTF-8; REQUIRES: locale.fr_FR.UTF-8; REQUIRES: locale.ru_RU.UTF-8; REQUIRES: locale.zh_CN.UTF-8

## Integration Points

This is direct coverage for named monetary punctuation facets. `money_get` and `money_put` consume the same values when parsing or formatting localized currency.

## Risks

Locale databases can disagree on the Russian monetary decimal point, and the sentinel value for the C locale must stay distinct from ordinary punctuation.

## Test/Build Signals

A passing run requires all named locale features declared by the file, honors any XFAIL annotations, and matches every narrow and wide assertion for both national and international facets.
