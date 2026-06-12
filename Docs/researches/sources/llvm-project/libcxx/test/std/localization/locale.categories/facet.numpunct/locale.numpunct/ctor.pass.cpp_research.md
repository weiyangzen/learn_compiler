# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/facet.numpunct/locale.numpunct/ctor.pass.cpp

## Purpose
Tests `std::numpunct` facet construction and locale ownership for `char` and conditionally `wchar_t`.

## Important APIs/Data Structures
- Template derived `my_facet<C>` from `std::numpunct<C>` with a static live-object counter.
- `std::locale` facet installation from heap and non-owned pointer.

## Control Flow
- For each character type, constructs a heap facet owned by a locale, then constructs a `refs=1` facet installed by address and verifies destruction timing.

## Dependencies
- Depends on `<locale>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Confirms generic locale facet lifetime behavior for the numeric punctuation facet.

## Risks
- Facet reference counts are subtle; regressions manifest as leaks, premature deletes, or double deletes.

## Test/Build Signals
- No file-local lit feature requirements or expected-failure directives are present.
- Primary compile dependencies/imports: <locale>, <cassert>, "test_macros.h".
- Static counters and runtime assertions detect lifetime behavior.
