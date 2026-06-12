# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.money.get/locale.money.get.members/get_long_double_fr_FR.pass.cpp

## Purpose
- Verifies `std::money_get` parsing of `long double` monetary values using the `fr_FR.UTF-8` monetary punctuation rules.

## Important APIs/Data Structures
- `std::money_get<char, cpp17_input_iterator<const char*>>` and optional `std::money_get<wchar_t, cpp17_input_iterator<const wchar_t*>>` derived facets.
- `std::moneypunct_byname<CharT, false>` and `<CharT, true>` installed into an `std::ios` object for national and international formats.
- `std::showbase`/`std::noshowbase`, `std::ios_base::iostate`, `long double` output, and iterator-position checks via `base(iter)`.

## Control Flow
- Imbues `fr_FR.UTF-8` monetary punctuation and parses comma-decimal, space-grouped Euro formats.
- Covers national Euro-symbol suffix and international `EUR` suffix forms, with and without `showbase`, including malformed symbol cases that should stop early or set `failbit`.
- For wide-character tests, normalizes the thousands separator through the file-local `convert_thousands_sep` helper and handles AIX separator differences.

## Dependencies
- Header dependencies visible in the file: `<locale>`, `<ios>`, `<streambuf>`, `<cassert>`, `"test_iterators.h"`, `"locale_helpers.h"`, `"platform_support.h"`, `"test_macros.h"`.
- Uses libc++ test locale-name macros from `platform_support.h` rather than spelling host-specific locale names inline.
- Uses `cpp17_input_iterator` and `base()` from `test_iterators.h` to force input-iterator parsing paths and verify final iterator positions.
- Uses `locale_helpers.h` for locale-specific currency symbols, sign formatting, or thousands-separator normalization.
- Uses `test_macros.h` feature macros and lit substitutions such as wide-character availability and C++ standard level checks.

## Integration Points
- Exercises the monetary input facet against real named-locale punctuation data rather than the default C locale.
- Connects stream locale state, moneypunct facets, input-iterator parsing, error-state reporting, and scaled monetary numeric output.

## Risks
- French monetary thousands separators vary across C libraries; the file carries a compile-time substitution and conversion helper to reduce that variance. NetBSD is expected-failing for missing LC_MONETARY.

## Test/Build Signals
- Lit annotations: `XFAIL: netbsd`; `REQUIRES: locale.fr_FR.UTF-8`; `ADDITIONAL_COMPILE_FLAGS: -DFR_MON_THOU_SEP=%{LOCALE_CONV_FR_FR_UTF_8_MON_THOUSANDS_SEP}`.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

