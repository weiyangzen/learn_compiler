# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.moneypunct/locale.moneypunct.members/decimal_point.pass.cpp

## Purpose

This file checks the default monetary decimal point sentinel.

## Important APIs/Data Structures

The focal API is `std::moneypunct<charT, International>::decimal_point()`. The test uses public derived classes around `std::moneypunct<char, false>`, `std::moneypunct<char, true>`, and the matching wide-character specializations when available.

## Control Flow

`main` constructs each default facet with `refs == 1` and asserts the returned `decimal_point` value or pattern. Default `moneypunct` returns `numeric_limits<charT>::max()` for national and international facets, indicating no ordinary decimal separator in the default monetary punctuation.
## Dependencies

The test depends on `<locale>`, `<cassert>`, `test_macros.h`, and for sentinel checks `<limits>`. Direct includes are <locale>, <limits>, <cassert>, "test_macros.h". Lit/build annotations: No explicit lit feature or XFAIL annotations.

## Integration Points

This protects the locale-neutral default monetary punctuation that `money_get` and `money_put` use unless a named or custom facet is imbued.

## Risks

Changing the sentinel would alter parsing/formatting behavior for the classic default monetary facet.

## Test/Build Signals

A passing run executes the char checks and, when wide characters are enabled, the wchar_t checks without requiring external locale availability.
