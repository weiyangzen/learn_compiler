# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.money.get/locale.money.get.members/get_long_double_ru_RU.pass.cpp

## Purpose
- Verifies `std::money_get` parsing of `long double` monetary values using the `ru_RU.UTF-8` monetary punctuation rules.

## Important APIs/Data Structures
- `std::money_get<char, cpp17_input_iterator<const char*>>` and optional `std::money_get<wchar_t, cpp17_input_iterator<const wchar_t*>>` derived facets.
- `std::moneypunct_byname<CharT, false>` and `<CharT, true>` installed into an `std::ios` object for national and international formats.
- `std::showbase`/`std::noshowbase`, `std::ios_base::iostate`, `long double` output, and iterator-position checks via `base(iter)`.

## Control Flow
- Imbues `ru_RU.UTF-8` monetary punctuation and obtains the locale currency symbol through `LocaleHelpers::currency_symbol_ru_RU()`.
- Parses comma-decimal, space-grouped ruble values for national and international forms, distinguishing optional symbol consumption without `showbase` from required full symbol consumption with `showbase`.
- Checks malformed `RUB` versus local-symbol combinations and repeats the matrix for wide strings with thousands-separator conversion.

## Dependencies
- Header dependencies visible in the file: `<locale>`, `<ios>`, `<streambuf>`, `<cassert>`, `"test_macros.h"`, `"test_iterators.h"`, `"locale_helpers.h"`, `"platform_support.h"`.
- Uses libc++ test locale-name macros from `platform_support.h` rather than spelling host-specific locale names inline.
- Uses `cpp17_input_iterator` and `base()` from `test_iterators.h` to force input-iterator parsing paths and verify final iterator positions.
- Uses `locale_helpers.h` for locale-specific currency symbols, sign formatting, or thousands-separator normalization.
- Uses `test_macros.h` feature macros and lit substitutions such as wide-character availability and C++ standard level checks.

## Integration Points
- Exercises the monetary input facet against real named-locale punctuation data rather than the default C locale.
- Connects stream locale state, moneypunct facets, input-iterator parsing, error-state reporting, and scaled monetary numeric output.

## Risks
- Russian currency symbols and monetary separators vary by platform C library; helper functions and compile-time separator substitutions are central to portability.

## Test/Build Signals
- Lit annotations: `XFAIL: netbsd`; `REQUIRES: locale.ru_RU.UTF-8`; `ADDITIONAL_COMPILE_FLAGS: -DRU_MON_THOU_SEP=%{LOCALE_CONV_RU_RU_UTF_8_MON_THOUSANDS_SEP}`; `XFAIL: glibc-old-ru_RU-decimal-point`.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

