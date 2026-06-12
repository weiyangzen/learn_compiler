# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/facet.numpunct/locale.numpunct/facet.numpunct.members/thousands_sep.pass.cpp

## Purpose
Checks `std::numpunct` public member `thousands_sep()` in the classic locale.

## Important APIs/Data Structures
- `std::use_facet<std::numpunct<C>>` and `thousands_sep()` for `char` plus conditional `wchar_t` coverage.
- `std::locale::classic()` behavior via a default classic locale object.

## Control Flow
- `main` obtains the `numpunct` facet and asserts the classic thousands separator `,` for `char` and `wchar_t`.
- Wide-character assertions are compiled only when `TEST_HAS_NO_WIDE_CHARACTERS` is not set.

## Dependencies
- Depends on `<locale>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Covers the public forwarding member that calls the underlying virtual `do_*` implementation.

## Risks
- Classic locale defaults are ABI-visible expectations for stream formatting and parsing.

## Test/Build Signals
- No file-local lit feature requirements or expected-failure directives are present.
- Primary compile dependencies/imports: <locale>, <cassert>, "test_macros.h".
- Runtime assertions compare exact classic values.
