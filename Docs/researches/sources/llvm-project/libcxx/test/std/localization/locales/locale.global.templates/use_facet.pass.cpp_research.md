# Research: sources/llvm-project/libcxx/test/std/localization/locales/locale.global.templates/use_facet.pass.cpp

## Purpose
Tests `std::use_facet` success, failure, and facet lifetime for a user-defined facet.

## Important APIs/Data Structures
- Custom `my_facet` with static `id`, lifetime flag, and global `facet_count`.
- `std::use_facet`, `std::bad_cast`, and locale facet installation.

## Control Flow
- When exceptions are enabled, attempts to use a missing facet and expects `bad_cast`.
- Installs `my_facet`, retrieves it, checks it is alive during locale lifetime, and verifies count returns to zero after destruction.

## Dependencies
- Depends on `<locale>`, `<cassert>`, `<typeinfo>`, and `test_macros.h`.

## Integration Points
- Covers the generic facet retrieval path used by all locale-dependent algorithms.

## Risks
- Facet lifetime and missing-facet diagnostics are shared infrastructure risks.

## Test/Build Signals
- No file-local lit feature requirements or expected-failure directives are present.
- Primary compile dependencies/imports: <locale>, <cassert>, <typeinfo>, "test_macros.h".
- Runtime assertions and optional exception checks.
