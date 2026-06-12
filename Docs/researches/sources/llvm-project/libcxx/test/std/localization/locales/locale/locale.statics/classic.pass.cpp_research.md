# Research: sources/llvm-project/libcxx/test/std/localization/locales/locale/locale.statics/classic.pass.cpp

## Purpose
Tests `std::locale::classic()` returns the `C` locale with the full standard facet set.

## Important APIs/Data Structures
- `std::locale::classic()`, `std::locale("C")`, `std::has_facet`, and standard facet families.

## Control Flow
- Obtains the classic locale, checks its name and equality to `std::locale("C")`, then validates the full facet set for character types.

## Dependencies
- Depends on `<locale>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Covers the baseline locale instance used by many other locale tests and default stream behavior.

## Risks
- Missing standard facets or char8_t codecvt availability changes are gated by XFAIL/flags.

## Test/Build Signals
- Lit/build directives in the file: XFAIL: availability-char8_t_support-missing; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS.
- Primary compile dependencies/imports: <locale>, <cassert>, "test_macros.h".
- Runtime name, equality, and facet-presence assertions.
