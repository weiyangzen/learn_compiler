# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.time/locale.time.put/ctor.pass.cpp

## Purpose
Tests `std::time_put<char, char*>` facet construction and locale ownership rules.

## Important APIs/Data Structures
- Derived `my_facet` from `std::time_put<char, char*>` with a static live-object counter.
- `std::locale(std::locale::classic(), facet*)` and facet reference-count constructor argument.

## Control Flow
- One block passes `new my_facet` to a locale and expects destruction with the locale.
- A second block constructs `my_facet f(1)`, installs its address into a locale, and verifies the locale does not delete it.

## Dependencies
- Depends on `<locale>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Confirms facet lifetime semantics shared by all `std::locale` facet ownership paths.

## Risks
- Incorrect reference-count handling can leak or double-delete facets.

## Test/Build Signals
- No file-local lit feature requirements or expected-failure directives are present.
- Primary compile dependencies/imports: <locale>, <cassert>, "test_macros.h".
- The static counter is the runtime leak/lifetime signal.
