# Research: sources/llvm-project/libcxx/test/std/localization/locale.stdcvt/depr.verify.cpp

## Purpose
Verifies deprecated diagnostics for `<codecvt>` names in C++17 through C++23 modes.

## Important APIs/Data Structures
- `std::codecvt_mode`, `std::codecvt_utf8<wchar_t>`, `std::codecvt_utf16<wchar_t>`, and `std::codecvt_utf8_utf16<wchar_t>`.

## Control Flow
- The file declares objects of each deprecated type and attaches `expected-warning` annotations.

## Dependencies
- Depends on `<codecvt>`.

## Integration Points
- Connects libc++ header attributes to the verify-test diagnostic harness.

## Risks
- Missing or renamed deprecation attributes would make migration diagnostics disappear.

## Test/Build Signals
- Lit/build directives in the file: REQUIRES: c++17 || c++20 || c++23; UNSUPPORTED: no-wide-characters.
- Primary compile dependencies/imports: <codecvt>.
- This is a compile-only verify test; expected warnings are the pass/fail signal.
