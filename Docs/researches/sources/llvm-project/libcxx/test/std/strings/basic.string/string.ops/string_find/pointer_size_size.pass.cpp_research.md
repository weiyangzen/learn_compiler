# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find/pointer_size_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find(const charT* s, size_type pos, size_type n) const`, including C++20 `constexpr` behavior. It searches for exactly the first `n` characters of a pointer-provided substring.

## Important APIs/Data Structures
The central API is `basic_string::find(pointer, pos, n)`. The test uses explicit needle length `n`, `S::size_type` positions, exact expected indexes, and `S::npos`.

## Control Flow
The helper asserts `noexcept`, compares the exact result, and validates that any successful match begins at or after `pos` and ends no later than `s.size()`. Multiple test groups cover empty, short, medium, and long haystacks with zero-length needles, partial needles, full needles, and positions beyond the end. Allocator variants and C++20 static evaluation run through the top-level `test`.

## Dependencies
The file includes `<string>` and `<cassert>`, plus `test_macros.h` and `min_allocator.h`. It relies on libc++ macros for constexpr and exception-specification assertions.

## Integration Points
This file is the bounded pointer substring overload in the `string_find` suite. It is especially relevant for callers with non-null-terminated buffers or intentionally truncated needles.

## Risks
Implementations can incorrectly treat `s` as null-terminated, mishandle zero-length needles, or accept matches that overrun the haystack. Position handling around `pos == size()` and `pos > size()` is heavily exercised.

## Test/Build Signals
Passing requires exact runtime indexes and successful C++20 `static_assert(test())`. Failures point to bounded forward substring search, allocator behavior, `noexcept`, or constexpr implementation.
