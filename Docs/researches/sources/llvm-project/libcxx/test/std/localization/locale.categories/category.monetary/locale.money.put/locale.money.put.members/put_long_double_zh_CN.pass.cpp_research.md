# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.money.put/locale.money.put.members/put_long_double_zh_CN.pass.cpp

## Purpose

This file checks `money_put::put` formatting of `long double` monetary units under the zh_CN monetary locale.

## Important APIs/Data Structures

The main API is `std::money_put<charT, cpp17_output_iterator<charT*> >::put(iter_type, bool intl, ios_base&, char_type fill, long double units)`. The test uses `my_facet` and `my_facetw` wrappers, locale-specific `std::moneypunct_byname` facets, output buffers, `cpp17_output_iterator`, `std::showbase`, `std::left`, `std::internal`, and `std::right`.

## Control Flow

`main` imbues a `std::ios` object with national and international `zh_CN.UTF-8` monetary punctuation for narrow and wide characters. It formats a matrix of values through `money_put::put`, converts the written buffer range into a string, and asserts exact output. The test validates dot decimals, comma grouping, national yuan symbols from `LocaleHelpers::currency_symbol_zh_CN()`, international `CNY` spelling and spacing, negative formatting, `showbase`, wide-character variants, and width/alignment padding.
## Dependencies

The test depends on libc++ locale formatting, platform locale availability, `test_iterators.h`, `platform_support.h`, and locale helper functions for non-ASCII symbols or separator normalization. Direct includes are <locale>, <ios>, <streambuf>, <cassert>, "test_macros.h", "test_iterators.h", "locale_helpers.h", "platform_support.h" // locale name macros. Lit/build annotations: XFAIL: netbsd; XFAIL: LIBCXX-FREEBSD-FIXME; REQUIRES: locale.zh_CN.UTF-8

## Integration Points

This is direct conformance coverage for monetary output from numeric units. It integrates `money_put` with `moneypunct_byname`, stream flags, field width state, fill characters, output iterators, and wide-character support.

## Risks

Chinese currency symbols and international spacing differ across platforms; FreeBSD and NetBSD are marked as known unsupported/problematic cases.

## Test/Build Signals

A passing run shows exact expected strings for national and international formatting, correct padding and width reset, and successful execution only when `locale.zh_CN.UTF-8` is available.
