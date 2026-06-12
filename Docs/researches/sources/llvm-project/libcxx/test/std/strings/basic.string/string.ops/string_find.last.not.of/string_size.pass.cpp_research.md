# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find.last.not.of/string_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find_last_not_of(const basic_string& str, size_type pos = npos) const`, including C++20 `constexpr` behavior. It searches backward for the last character not contained in another string.

## Important APIs/Data Structures
The important API is `basic_string::find_last_not_of(const basic_string&, size_type)`. The same `S` type represents the haystack and rejected set, with `S::npos` for no result and `min_allocator` for allocator-sensitive coverage.

## Control Flow
Helper overloads cover explicit `pos` and default `pos = npos`, assert `noexcept`, check exact results, and validate bounds. `test0` enumerates explicit-position cases and `test1` exercises default-position searches. The top-level test includes an LWG 2946 braced-initializer case.

## Dependencies
The file includes `<string>` and `<cassert>`, with `test_macros.h` and `min_allocator.h`. It uses libc++ macros for constexpr, standard-version, and `noexcept` assertions.

## Integration Points
This file is the owning-string overload in the backward negative-membership suite. It complements the pointer and string-view overloads and protects the overload set affected by LWG 2946.

## Risks
Risks include off-by-one backward scanning, improper clamping of `pos`, incorrect handling of empty rejected strings, and overload-resolution changes for braced arguments. All-rejected cases must return `S::npos`.

## Test/Build Signals
The file passes when runtime assertions succeed for both allocator variants and C++20 static evaluation compiles. A failure points to `find_last_not_of` semantics, exception specification, allocator behavior, or constexpr support.
