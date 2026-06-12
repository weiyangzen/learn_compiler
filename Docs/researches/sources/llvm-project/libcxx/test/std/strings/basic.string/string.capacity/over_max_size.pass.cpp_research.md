# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.capacity/over_max_size.pass.cpp

## Purpose
This runtime conformance test covers `std::basic_string` capacity and size-management APIs. It is scoped as a libc++ standard-library test and validates observable standard behavior rather than implementation internals.

## Important APIs/Data Structures
The file documents and exercises `<string>`; `size_type max_size() const; // constexpr since C++20`. The concrete code references `std::basic_string<char`, `std::char_traits<char>`, `std::length_error`, `std::size_t`, `std::string>`, `min_allocator`.

## Control Flow
`main` runs a sequence of focused scenarios, usually separated into small braced blocks (0 visible block starter(s)). exception paths are isolated in helper functions and checked by catching the standard exception type runtime assertions compare returned values, object state, iterators, and strings after each operation Helper/test functions present: test, test_string, main.

## Dependencies
Standard/library includes: `string`, `cassert`, `stdexcept`. Local libc++ test dependencies: `test_macros.h`, `min_allocator.h`. Feature/test macros seen: `TEST_STD_VER`, `UNSUPPORTED`.

## Integration Points
Integrates with `<string>` ABI-sensitive storage, allocators, traits, literal namespaces, iterator/range concepts, and sanitizer annotations used by libc++ string tests.

## Risks
exception-dependent coverage is skipped or weakened in no-exceptions configurations; string storage behavior depends on SSO, allocator limits, and sanitizer annotations.

## Test/Build Signals
Test mode: normal libc++ pass test. Signals: 2 runtime assertion(s). Additional build signals: has UNSUPPORTED constraints, contains standard-version gates. Runner directives: no-exceptions; using-built-library-before-llvm-21.
