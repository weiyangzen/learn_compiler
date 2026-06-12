# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.moneypunct/locale.moneypunct.members/neg_format.pass.cpp

## Purpose

This file checks the default negative monetary pattern.

## Important APIs/Data Structures

The focal API is `std::moneypunct<charT, International>::neg_format()`. The test uses public derived classes around `std::moneypunct<char, false>`, `std::moneypunct<char, true>`, and the matching wide-character specializations when available.

## Control Flow

`main` constructs each default facet with `refs == 1` and asserts the returned `neg_format` value or pattern. For char and wchar_t, national and international facets return a pattern with fields `symbol`, `sign`, `none`, and `value`.
## Dependencies

The test depends on `<locale>`, `<cassert>`, `test_macros.h`, and for sentinel checks `<limits>`. Direct includes are <locale>, <limits>, <cassert>, "test_macros.h". Lit/build annotations: No explicit lit feature or XFAIL annotations.

## Integration Points

This protects the locale-neutral default monetary punctuation that `money_get` and `money_put` use unless a named or custom facet is imbued.

## Risks

Pattern order is consumed by `money_put` and `money_get`; changing it can move signs/symbols or affect padding placement.

## Test/Build Signals

A passing run executes the char checks and, when wide characters are enabled, the wchar_t checks without requiring external locale availability.
