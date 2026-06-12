# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formattable/concept.formattable.compile.pass.cpp

## Purpose
This large compile-only test validates the C++23 `std::formattable<T, charT>` concept across standard formatters, disabled types, ranges, chrono types, volatile-qualified cases, and user-defined abstract types.

## Important APIs/Data Structures
The central API is `std::formattable<T, CharT>`. Helper templates assert formattability or non-formattability across cv/ref variants. The matrix covers P0645 core formatting, P1361 chrono formatting, abandoned P1636 library-type candidates, P2286 range formatting, LWG3631 volatile exclusions, LWG3944 cross-character exclusions, disabled pointers/enums/classes, and a custom `std::formatter<abstract, CharT>`.

## Control Flow
The `test<CharT>()` dispatcher runs specialized blocks for each standards paper or issue area. `test()` invokes it for `char`, optional `wchar_t`, and nonstandard formatter character types `char8_t`, `char16_t`, and `char32_t`, where standard formatter availability should generally be disabled.

## Dependencies
The file includes many standard library headers to instantiate candidate formatters, plus `test_macros.h` and `min_allocator.h`. It conditionally includes `<regex>` and `<thread>` based on localization and thread support.

## Integration Points
`std::formattable` gates generic formatting code and range formatting participation. This file ties together formatter specializations declared across many headers.

## Risks
Feature availability macros are central: localization, threads, filesystem, and time-zone database support change expected results. Range and chrono formatter additions must update this matrix deliberately. Non-`char`/`wchar_t` character types are a recurring source of accidental enablement.

## Test/Build Signals
Success is clean compilation in C++23 and newer. Static assertion failures identify specific formattable concept regressions for a type/category pair.
