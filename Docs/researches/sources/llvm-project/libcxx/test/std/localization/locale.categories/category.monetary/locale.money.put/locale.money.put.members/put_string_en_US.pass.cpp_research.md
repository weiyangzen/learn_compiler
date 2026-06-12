# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.money.put/locale.money.put.members/put_string_en_US.pass.cpp

## Purpose

This file verifies `std::money_put<charT, OutputIterator>::put` when formatting monetary values supplied as digit strings under the en_US monetary locale.

## Important APIs/Data Structures

The main API is `money_put::put(iter_type, bool intl, ios_base&, char_type fill, const string_type& digits)`. It uses narrow and wide `money_put` facets, `cpp17_output_iterator`, en_US `moneypunct_byname` facets, `std::showbase`, adjustment flags, fixed output buffers, and `base(iter)` to form the actual result string.

## Control Flow

`main` imbues a `std::ios` with en_US national and international monetary punctuation. It formats digit strings such as `0`, `-1`, and `123456789` in national and international modes, with and without `showbase`, and then checks left/internal/right padding with width `20`. The wide-character block repeats the same matrix when wide characters are enabled.
## Dependencies

The test depends on the en_US UTF-8 locale, libc++ money output facets, `test_iterators.h`, `platform_support.h`, and standard stream formatting flags. Direct includes are <locale>, <ios>, <streambuf>, <cassert>, "test_macros.h", "test_iterators.h", "platform_support.h" // locale name macros. Lit/build annotations: XFAIL: LIBCXX-ANDROID-FIXME; REQUIRES: locale.en_US.UTF-8

## Integration Points

This complements the long-double en_US test by covering the overload that receives already-normalized monetary digits. It exercises the same `moneypunct_byname` data and stream formatting integration.

## Risks

String-input money formatting can mishandle signs, fractional placement, symbol insertion, Windows parenthesized negative output, or `ios.width()` reset independently from the numeric overload.

## Test/Build Signals

A passing run produces exact en_US strings for all narrow and wide cases, handles platform-specific negative output, and observes the Android XFAIL and en_US locale requirement.
