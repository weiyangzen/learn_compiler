# Research: sources/llvm-project/libcxx/test/std/localization/locales/locale.global.templates/has_facet.pass.cpp

## Purpose
Tests `std::has_facet` for built-in and user-defined facets.

## Important APIs/Data Structures
- Custom `my_facet` deriving from `std::locale::facet` with static `std::locale::id`.
- `std::has_facet`, `std::ctype<char>`, and locale construction with a facet pointer.

## Control Flow
- Checks default locale has `ctype<char>` but not `my_facet`, then installs `my_facet` and verifies it is present.

## Dependencies
- Depends on `<locale>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Covers generic facet lookup infrastructure.

## Risks
- Facet IDs must be unique and registered correctly for user facets.

## Test/Build Signals
- No file-local lit feature requirements or expected-failure directives are present.
- Primary compile dependencies/imports: <locale>, <cassert>, "test_macros.h".
- Runtime assertions validate lookup results.
