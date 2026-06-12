# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.monetary/locale.money.get/locale.money.get.members/get_long_double_en_US.pass.cpp

## Purpose
- Verifies `std::money_get` parsing of `long double` monetary values using the `en_US.UTF-8` monetary punctuation rules.

## Important APIs/Data Structures
- `std::money_get<char, cpp17_input_iterator<const char*>>` and optional `std::money_get<wchar_t, cpp17_input_iterator<const wchar_t*>>` derived facets.
- `std::moneypunct_byname<CharT, false>` and `<CharT, true>` installed into an `std::ios` object for national and international formats.
- `std::showbase`/`std::noshowbase`, `std::ios_base::iostate`, `long double` output, and iterator-position checks via `base(iter)`.

## Control Flow
- Imbues `en_US.UTF-8` national and international moneypunct facets into a shared `std::ios` object.
- Parses zero, negative cents, grouped positive/negative values, ungrouped negatives, symbol-bearing national `$...` inputs, and international `USD ...` inputs.
- Checks success cases for EOF and scaled cent values such as `123456789`, and failure cases where the wrong symbol form is supplied.
- Repeats the same matrix for wide strings when wide characters are enabled.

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
- Depends on installed `en_US.UTF-8` monetary data and on helper formatting for negative values. Android is marked expected-failing.

## Test/Build Signals
- Lit annotations: `XFAIL: LIBCXX-ANDROID-FIXME`; `REQUIRES: locale.en_US.UTF-8`.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

