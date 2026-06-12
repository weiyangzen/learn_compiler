# Research: sources/gcc/libstdc++-v3/testsuite/22_locale/conversions/string/requirements/typedefs-2.cc

## Purpose
This compile-only requirements test checks that the targeted locale component exposes the typedefs required by the standard synopsis. The file serves as an API-shape guard rather than a behavior test.
Context note: source comment identifies the target as `22.3.3.2.2  String conversions`.

## Important APIs/Data Structures
- Data structures / local types: alias `alloc` = `__gnu_test::uneq_allocator<T>`; alias `Str` = `std::basic_string<C, std::char_traits<C>, alloc<C>>`; alias `wconv` = `std::wstring_convert<cvt, wchar_t, alloc<wchar_t>, alloc<char>>`.

## Control Flow
The file uses a minimal compile-only path to validate type relationships and required typedef members.

## Dependencies
- Headers: `locale`, `string`, `type_traits`, `testsuite_allocator.h`

## Integration Points
- Integrates with the libstdc++ DejaGnu testsuite as a focused regression or conformance probe for one locale subfeature.

## Risks
- Encoding sensitivity: regressions can depend on charset conversion support, endianness expectations, or platform codecvt behavior.
- The exercised APIs are deprecated, so future library cleanup or warning policy changes could affect the build expectations before functionality actually disappears.

## Test/Build Signals
- dg directives: // { dg-do compile { target c++11 } }; // { dg-warning "deprecated" "" { target c++17 } 35 }
- Expected to emit deprecation warnings in C++17 for the legacy conversion wrappers.
