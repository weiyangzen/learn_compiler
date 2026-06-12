# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find.last.of/string_view_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find_last_of(basic_string_view sv, size_type pos = npos) const`, including C++20 `constexpr` execution. It searches backward for the last haystack character contained in a non-owning view.

## Important APIs/Data Structures
The primary API is `basic_string::find_last_of(basic_string_view, size_type)`. `S` is a `basic_string` using either `std::allocator` or `min_allocator`, and `SV` is the matching `basic_string_view`.

## Control Flow
Helper overloads cover explicit and default positions, assert `noexcept`, compare exact results, and validate successful indexes. `test0` provides explicit-position cases; `test1` covers the default `pos = npos` path. The top-level test runs allocator variants and C++20 static evaluation.

## Dependencies
The file includes `<string>` and `<cassert>`, plus `test_macros.h` and `min_allocator.h`. It depends on string-view support and libc++ test macros for constexpr and exception-specification checks.

## Integration Points
This file is the string-view counterpart in the `find_last_of` suite. It ensures the modern non-owning overload matches pointer and string overload semantics.

## Risks
Risks include assuming the view is null-terminated, selecting an unintended overload, or mishandling reverse-search boundaries. Empty views and oversized positions are important covered cases.

## Test/Build Signals
Passing requires clean runtime assertions and successful `static_assert(test())` in C++20 and later. Failures indicate problems in view-based reverse membership search, allocator instantiation, `noexcept`, or constexpr support.
