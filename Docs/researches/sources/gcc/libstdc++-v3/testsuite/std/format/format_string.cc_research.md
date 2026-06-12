# Research: sources/gcc/libstdc++-v3/testsuite/std/format/format_string.cc

## Purpose
Covers the compile-time construction rules for `std::format_string` from a type with only a `consteval` string-view conversion.

## Important APIs/Data Structures
The important pieces are the local `Str` type, its `consteval operator std::string_view()`, and the `std::format_string<>` constructors and conversion rules checked by `std::is_constructible_v` and `std::is_convertible_v`.

## Control Flow
Two `static_assert`s verify that `const Str&` can build and convert to `std::format_string<>`, then a `constinit` global object `s` instantiates the path concretely.

## Dependencies
The only dependency is `<format>`.

## Integration Points
This is a compile-only regression test for compile-time format-string detection logic around consteval conversions.

## Risks
It narrowly targets construction and conversion and does not exercise actual formatting with the resulting string object.

## Test/Build Signals
Successful compilation with the `static_assert`s intact is the full signal.
