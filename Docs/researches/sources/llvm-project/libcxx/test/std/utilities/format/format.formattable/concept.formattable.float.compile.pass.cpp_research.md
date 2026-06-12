# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formattable/concept.formattable.float.compile.pass.cpp

## Purpose
This compile-only test isolates `std::formattable` coverage for floating-point types.

## Important APIs/Data Structures
The central API is `std::formattable<T, CharT>` for `float`, `double`, and `long double`. The helper treats `char` and optional `wchar_t` as supported formatter character types and other character types as disabled.

## Control Flow
`test<CharT>()` asserts formattability for the three floating types under supported character types. `test()` runs that for `char`, optional `wchar_t`, `char8_t`, `char16_t`, `char32_t`, and `int`.

## Dependencies
The file includes `<concepts>`, `<format>`, and `test_macros.h`. It is C++23-only.

## Integration Points
This complements the main formattable concept test while keeping floating-point checks separate, likely because floating formatter availability has distinct build constraints.

## Risks
Formatter enablement for nonstandard character types can accidentally leak through generic arithmetic specializations. Long-double support can vary by target, so the concept layer must still report accurately.

## Test/Build Signals
Success is clean compilation with all static assertions satisfied. Any mismatch indicates incorrect formatter/concept participation for floating types.
