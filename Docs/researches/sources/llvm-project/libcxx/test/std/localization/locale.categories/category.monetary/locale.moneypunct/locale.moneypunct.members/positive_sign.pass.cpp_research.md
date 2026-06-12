# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.moneypunct/locale.moneypunct.members/positive_sign.pass.cpp

## Purpose

This file checks the default positive monetary sign.

## Important APIs/Data Structures

The focal API is `std::moneypunct<charT, International>::positive_sign()`. The test uses public derived classes around `std::moneypunct<char, false>`, `std::moneypunct<char, true>`, and the matching wide-character specializations when available.

## Control Flow

`main` constructs each default facet with `refs == 1` and asserts the returned `positive_sign` value or pattern. Default `moneypunct` returns an empty positive sign string for both character widths and international modes.
## Dependencies

The test depends on `<locale>`, `<cassert>`, `test_macros.h`, and for sentinel checks `<limits>`. Direct includes are <locale>, <limits>, <cassert>, "test_macros.h". Lit/build annotations: No explicit lit feature or XFAIL annotations.

## Integration Points

This protects the locale-neutral default monetary punctuation that `money_get` and `money_put` use unless a named or custom facet is imbued.

## Risks

A non-empty default positive sign would alter money formatting and accepted input in classic-locale behavior.

## Test/Build Signals

A passing run executes the char checks and, when wide characters are enabled, the wchar_t checks without requiring external locale availability.
