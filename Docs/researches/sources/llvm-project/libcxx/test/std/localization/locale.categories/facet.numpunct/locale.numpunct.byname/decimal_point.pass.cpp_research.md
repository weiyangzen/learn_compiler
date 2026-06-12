# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/facet.numpunct/locale.numpunct.byname/decimal_point.pass.cpp

## Purpose
Validates `std::numpunct` decimal separators obtained from `C`, English UTF-8, and French UTF-8 named locales.

## Important APIs/Data Structures
- `std::locale`, `std::use_facet<std::numpunct<C>>`, and `numpunct::decimal_point()` for `char` and conditionally `wchar_t`.

## Control Flow
- Constructs each locale, fetches the `numpunct` facet, and asserts `.` for `C`/English and `,` for French.

## Dependencies
- Depends on `<locale>`, `<cassert>`, `test_macros.h`, and `platform_support.h`.

## Integration Points
- Bridges libc++ facets to platform LC_NUMERIC data through named locale construction.

## Risks
- Named locale availability and wide-character support are platform-dependent.

## Test/Build Signals
- Lit/build directives in the file: REQUIRES: locale.en_US.UTF-8; REQUIRES: locale.fr_FR.UTF-8.
- Primary compile dependencies/imports: <locale>, <cassert>, "test_macros.h", "platform_support.h" // locale name macros.
- `REQUIRES` gates locale availability; runtime assertions validate separators.
