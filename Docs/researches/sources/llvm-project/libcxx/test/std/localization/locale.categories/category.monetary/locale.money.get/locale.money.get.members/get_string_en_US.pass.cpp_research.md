# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.money.get/locale.money.get.members/get_string_en_US.pass.cpp

## Purpose

This file verifies `std::money_get<charT, InputIterator>::get` when extracting monetary values into `string_type` under an en_US monetary locale.

## Important APIs/Data Structures

The main APIs are `std::money_get<char, cpp17_input_iterator<const char*> >::get`, the wide-character equivalent when enabled, `std::moneypunct_byname<charT, International>`, `std::ios_base::iostate`, `std::showbase`/`std::noshowbase`, and `cpp17_input_iterator`/`base(iter)` from the test iterator support.

## Control Flow

`main` builds a dummy `std::ios`, imbues it with national and international en_US `moneypunct_byname` facets for char and wchar_t, then constructs exposed test facets. It repeatedly feeds monetary strings such as `0.00`, `1,234,567.89`, `$1,234,567.89`, and `USD 1,234,567.89` into `get`, checking the returned iterator position, stream error bits, and normalized digit string. The wide-character half repeats the same matrix for `std::wstring`. A final check uses a null input range and preserves the initialized output string while setting `failbit | eofbit`.
## Dependencies

The test depends on the en_US UTF-8 locale, libc++ locale facets, stream state machinery, locale helper functions for platform-specific negative en_US spelling, and test iterators. Direct includes are <locale>, <ios>, <streambuf>, <cassert>, "test_macros.h", "test_iterators.h", "locale_helpers.h", "platform_support.h" // locale name macros. Lit/build annotations: XFAIL: LIBCXX-ANDROID-FIXME; REQUIRES: locale.en_US.UTF-8

## Integration Points

This is direct conformance coverage for `money_get` string extraction. It also indirectly validates `moneypunct_byname` data because parsing behavior depends on currency symbol, sign, grouping, decimal point, and fractional digit metadata.

## Risks

Locale parsing is sensitive to platform negative patterns, optional currency symbols, `showbase`, and malformed international input. Iterator-position assertions catch partial-consumption bugs as well as value-conversion bugs.

## Test/Build Signals

A passing run consumes complete valid inputs with `eofbit`, rejects mismatched currency symbols with `failbit` at the expected position, handles wchar_t unless disabled by `TEST_HAS_NO_WIDE_CHARACTERS`, and is gated by `locale.en_US.UTF-8` with Android XFAIL.
