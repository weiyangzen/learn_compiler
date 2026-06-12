# Research: sources/llvm-project/libcxx/test/std/localization/locales/locale/locale.cons/locale_facetptr.pass.cpp

## Purpose
Tests a `std::locale` constructor/operator path: installs a custom `locale::facet` pointer into an existing locale and verifies null facet pointers leave a locale unchanged.

## Important APIs/Data Structures
- `std::locale` construction/assignment APIs for this file.
- `std::has_facet` checks over collate, ctype, codecvt, money, numeric, time, and messages facets.
- `platform_support.h` named locale macros and `globalMemCounter` where included.

## Control Flow
- Installs a custom `locale::facet` pointer into an existing locale and verifies null facet pointers leave a locale unchanged.
- Shared helper functions `check_for` and `check` validate the required facet set for `char`, conditional `wchar_t`, `char16_t`, `char32_t`, and C++20 `char8_t` codecvt facets.

## Dependencies
- Depends on `<locale>`, `<cassert>`, `<new>` or helper headers as included, plus `test_macros.h`, `platform_support.h`, and often `count_new.h`.

## Integration Points
- Covers the locale object model that owns and combines all category facets.

## Risks
- Named locale availability, `char8_t` availability, sanitizer allocation interposition, and deprecated codecvt facets are explicitly gated in these tests.

## Test/Build Signals
- Lit/build directives in the file: REQUIRES: locale.ru_RU.UTF-8; XFAIL: availability-char8_t_support-missing; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS.
- Primary compile dependencies/imports: <locale>, <new>, <cassert>, "count_new.h", "test_macros.h", "platform_support.h" // locale name macros.
- Runtime facet-presence, equality, name, exception, and allocation assertions vary by constructor path.
