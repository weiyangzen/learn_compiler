# Research: sources/llvm-project/libcxx/test/std/localization/locales/locale.convenience/classification/islower.pass.cpp

## Purpose
Validates locale-aware `std::islower(char, const std::locale&)` classification in the default locale.

## Important APIs/Data Structures
- `std::islower` from `<locale>` and a default-constructed `std::locale`.
- A fixed ASCII sample set: space, `<`, backspace, letters, digits, `.`, and `+`.

## Control Flow
- `main` constructs `std::locale l` and asserts that lowercase ASCII letters are accepted while uppercase, digits, punctuation, space, and control characters are rejected.

## Dependencies
- Depends on `<locale>`, `<cassert>`, and `test_macros.h`.

## Integration Points
- Covers the convenience template forwarding through the locale `ctype` facet.

## Risks
- The test intentionally uses simple classic-locale ASCII samples; it does not cover named locales or non-ASCII classification.

## Test/Build Signals
- No file-local lit feature requirements or expected-failure directives are present.
- Primary compile dependencies/imports: <locale>, <cassert>, "test_macros.h".
- Runtime assertions are the sole signal.
