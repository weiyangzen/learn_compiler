# Research: sources/llvm-project/libc/test/src/string/StrchrTest.h

## Purpose
`sources/llvm-project/libc/test/src/string/StrchrTest.h` provides reusable fixtures for character-search functions with `strchr` and `strrchr` semantics.

## Important APIs/Data Structures
Important types are `template <auto Func> struct StrchrTest` and `template <auto Func> struct StrrchrTest`, both deriving from the unit-test fixture. The `STRCHR_TEST` and `STRRCHR_TEST` macros emit named `TEST_F` cases for a concrete function.

## Control Flow
The forward-search fixture checks first, middle, last, null terminator, missing character, source immutability, duplicates choosing the first occurrence, and empty strings. The reverse-search fixture mirrors those checks but adds the rule that bytes after the first null terminator are ignored and duplicates choose the last occurrence before the terminator.

## Dependencies
The header depends on `test/UnitTest/Test.h`; concrete test files provide the function header and macro invocation. CMake registers it as `strchr_test_support`.

## Integration Points
It integrates shared behavior coverage for `strchr` and related reverse-search wrappers without duplicating the same assertions in each file.

## Risks
Risks include coverage limited to narrow constant strings and char values. It checks returned suffix strings rather than raw pointer arithmetic in most cases, though empty-string null-terminator tests compare exact pointers.

## Test/Build Signals
Build signal: macro expansion compiles for the concrete function pointer. Test signal: all generated search, duplicate, null, and immutability cases pass.
