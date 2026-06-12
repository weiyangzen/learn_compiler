# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.money.put/locale.money.put.members/put_long_double_ru_RU.pass.cpp

## Purpose

This file checks `money_put::put` formatting of `long double` monetary units under the ru_RU monetary locale.

## Important APIs/Data Structures

The main API is `std::money_put<charT, cpp17_output_iterator<charT*> >::put(iter_type, bool intl, ios_base&, char_type fill, long double units)`. The test uses `my_facet` and `my_facetw` wrappers, locale-specific `std::moneypunct_byname` facets, output buffers, `cpp17_output_iterator`, `std::showbase`, `std::left`, `std::internal`, and `std::right`.

## Control Flow

`main` imbues a `std::ios` object with national and international `ru_RU.UTF-8` monetary punctuation for narrow and wide characters. It formats a matrix of values through `money_put::put`, converts the written buffer range into a string, and asserts exact output. The test validates comma decimals, Russian monetary grouping, national currency symbols from `LocaleHelpers::currency_symbol_ru_RU()`, international `RUB` symbols, negative formatting, `showbase`, wide-character conversion, and alignment padding.
## Dependencies

The test depends on libc++ locale formatting, platform locale availability, `test_iterators.h`, `platform_support.h`, and locale helper functions for non-ASCII symbols or separator normalization. Direct includes are <locale>, <ios>, <streambuf>, <cassert>, "test_macros.h", "test_iterators.h", "locale_helpers.h", "platform_support.h" // locale name macros. Lit/build annotations: XFAIL: netbsd; REQUIRES: locale.ru_RU.UTF-8; ADDITIONAL_COMPILE_FLAGS: -DRU_MON_THOU_SEP=%{LOCALE_CONV_RU_RU_UTF_8_MON_THOUSANDS_SEP}; XFAIL: glibc-old-ru_RU-decimal-point

## Integration Points

This is direct conformance coverage for monetary output from numeric units. It integrates `money_put` with `moneypunct_byname`, stream flags, field width state, fill characters, output iterators, and wide-character support.

## Risks

Russian locale data has known old-glibc decimal-point differences and platform-varying thousands separators; the file carries explicit XFAIL and helper normalization for those cases.

## Test/Build Signals

A passing run shows exact expected strings for national and international formatting, correct padding and width reset, and successful execution only when `locale.ru_RU.UTF-8` plus `RU_MON_THOU_SEP` compile-time locale-conv data is available.
