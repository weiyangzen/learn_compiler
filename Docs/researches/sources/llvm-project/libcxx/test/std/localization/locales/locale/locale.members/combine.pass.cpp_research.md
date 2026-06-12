# Research: sources/llvm-project/libcxx/test/std/localization/locales/locale/locale.members/combine.pass.cpp

## Purpose
Tests `std::locale::combine<Facet>` with a user-defined facet and missing-facet error handling.

## Important APIs/Data Structures
- Custom `my_facet` deriving from `std::locale::facet`.
- `std::locale::combine`, `std::has_facet`, `std::use_facet`, and `std::runtime_error`.

## Control Flow
- Combines `my_facet` from one locale into another and verifies the resulting unnamed locale contains it.
- When exceptions are enabled, combining a missing facet is expected to throw.

## Dependencies
- Depends on `<locale>`, `<stdexcept>`, `<cassert>`, `count_new.h`, and `test_macros.h`.

## Integration Points
- Covers selective facet composition, a core locale customization mechanism.

## Risks
- Missing-facet detection and unnamed locale equality/name behavior must remain consistent.

## Test/Build Signals
- Lit/build directives in the file: XFAIL: availability-char8_t_support-missing; ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS.
- Primary compile dependencies/imports: <locale>, <stdexcept>, <cassert>, "count_new.h", "test_macros.h".
- Runtime assertions and memory counter checks are the signal.
