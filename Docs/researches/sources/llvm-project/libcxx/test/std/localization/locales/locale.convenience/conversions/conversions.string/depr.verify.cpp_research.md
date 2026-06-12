# Research: sources/llvm-project/libcxx/test/std/localization/locales/locale.convenience/conversions/conversions.string/depr.verify.cpp

## Purpose
Verifies deprecation diagnostics for `std::wstring_convert` and `std::codecvt_utf8<wchar_t>`.

## Important APIs/Data Structures
- `std::wstring_convert<std::codecvt_utf8<wchar_t>>`.

## Control Flow
- Declares one global converter object with `expected-warning` annotations.

## Dependencies
- Depends on `<codecvt>` and `<locale>`.

## Integration Points
- Checks deprecation attributes through the libc++ verify harness.

## Risks
- Diagnostic wording or attribute placement changes can break this compile-only test.

## Test/Build Signals
- Lit/build directives in the file: ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX26_REMOVED_WSTRING_CONVERT; REQUIRES: c++17 || c++20 || c++23; UNSUPPORTED: no-wide-characters.
- Primary compile dependencies/imports: <codecvt>, <locale>.
- Expected warnings are the signal.
