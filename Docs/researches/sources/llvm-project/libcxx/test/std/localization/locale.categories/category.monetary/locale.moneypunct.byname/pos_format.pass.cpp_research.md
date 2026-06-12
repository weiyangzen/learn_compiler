# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.moneypunct.byname/pos_format.pass.cpp

## Purpose

This file checks locale-backed positive monetary `money_base::pattern` ordering.

## Important APIs/Data Structures

The focal API is `std::moneypunct_byname<charT, International>::pos_format()`. The file defines small public derived facet classes for `char` national, `char` international, and, when enabled, `wchar_t` national/international specializations so protected facet construction can be exercised directly.

## Control Flow

`main` constructs byname facets for the C locale and for en_US, fr_FR, ru_RU, and zh_CN UTF-8 locales, then asserts the returned `pos_format` data for national and international modes. The file mirrors the negative-format coverage but calls `pos_format()`, validating field ordering for C, en_US, fr_FR, ru_RU, and zh_CN in national and international modes for narrow and wide characters.
## Dependencies

The test depends on named platform locales, `<locale>`, `<cassert>`, `test_macros.h`, `platform_support.h`, and in some cases `locale_helpers.h` for platform-normalized monetary data. Direct includes are <locale>, <limits>, <cassert>, "test_macros.h", "platform_support.h" // locale name macros. Lit/build annotations: XFAIL: netbsd; XFAIL: LIBCXX-FREEBSD-FIXME; REQUIRES: locale.en_US.UTF-8; REQUIRES: locale.fr_FR.UTF-8; REQUIRES: locale.ru_RU.UTF-8; REQUIRES: locale.zh_CN.UTF-8

## Integration Points

This is direct coverage for named monetary punctuation facets. `money_get` and `money_put` consume the same values when parsing or formatting localized currency.

## Risks

Positive format data is supplied by platform locale databases; known NetBSD and FreeBSD differences are recorded with XFAIL annotations.

## Test/Build Signals

A passing run requires all named locale features declared by the file, honors any XFAIL annotations, and matches every narrow and wide assertion for both national and international facets.
