# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/facet.numpunct/locale.numpunct.byname/thousands_sep.pass.cpp

## Purpose
Checks locale-specific thousands separators for `C`, English UTF-8, and French UTF-8 locales.

## Important APIs/Data Structures
- `numpunct::thousands_sep()` for narrow and wide facets.
- `LocaleHelpers::thousands_sep_or_default` and `FR_THOU_SEP` for wide French separator handling.

## Control Flow
- Fetches `numpunct` facets from three locales and asserts comma for `C`/English plus a platform-selected French separator.

## Dependencies
- Depends on `<locale>`, `<cassert>`, `test_macros.h`, `locale_helpers.h`, and `platform_support.h`.

## Integration Points
- Uses lit-provided locale-conv data to make the wide French separator expectation track the platform locale database.

## Risks
- French LC_NUMERIC data varies, including U+202F handling in glibc; incorrect compile-time locale data breaks the wide assertion.

## Test/Build Signals
- Lit/build directives in the file: XFAIL: netbsd; XFAIL: LIBCXX-FREEBSD-FIXME; REQUIRES: locale.en_US.UTF-8; REQUIRES: locale.fr_FR.UTF-8; ADDITIONAL_COMPILE_FLAGS: -DFR_THOU_SEP=%{LOCALE_CONV_FR_FR_UTF_8_THOUSANDS_SEP}.
- Primary compile dependencies/imports: <locale>, <cassert>, "test_macros.h", "locale_helpers.h", "platform_support.h" // locale name macros.
- `ADDITIONAL_COMPILE_FLAGS` injects the French thousands-separator value; runtime assertions validate both character widths.
