# Research: sources/llvm-project/libcxx/test/std/localization/locales/locale.convenience/conversions/conversions.buffer/depr.verify.cpp

## Purpose
Verifies deprecation diagnostics for `std::wbuffer_convert` and its `std::codecvt_utf8<wchar_t>` codecvt argument.

## Important APIs/Data Structures
- `std::wbuffer_convert<std::codecvt_utf8<wchar_t>>`.

## Control Flow
- Declares one global converter object with `expected-warning` annotations for both the converter and codecvt type.

## Dependencies
- Depends on `<codecvt>` and `<locale>`.

## Integration Points
- Checks libc++ deprecation attributes through the verify harness.

## Risks
- Diagnostic text or attribute placement changes can break this compile-only test.

## Test/Build Signals
- Lit/build directives in the file: REQUIRES: c++17 || c++20 || c++23; XFAIL: no-wide-characters.
- Primary compile dependencies/imports: <codecvt>, <locale>.
- Expected warnings are the signal.
