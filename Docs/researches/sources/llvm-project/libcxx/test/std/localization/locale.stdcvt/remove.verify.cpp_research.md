# Research: sources/llvm-project/libcxx/test/std/localization/locale.stdcvt/remove.verify.cpp

## Purpose
Verifies `<codecvt>` names are unavailable in post-C++23 modes where the facility is removed.

## Important APIs/Data Structures
- Removed `std::codecvt_mode`, `std::codecvt_utf8`, `std::codecvt_utf16`, and `std::codecvt_utf8_utf16`.

## Control Flow
- Declares objects of removed names and annotates each line with the expected compile error.

## Dependencies
- Depends on `<codecvt>`.

## Integration Points
- Checks the C++26 removal gate in libc++ headers.

## Risks
- Accidentally leaving removed declarations visible would violate the configured standard mode.

## Test/Build Signals
- Lit/build directives in the file: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20, c++23; UNSUPPORTED: no-wide-characters.
- Primary compile dependencies/imports: <codecvt>.
- Compile-only verify expected errors are the signal.
