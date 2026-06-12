# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_rfind/pointer_size_size.pass.cpp

## Purpose
This test verifies `std::basic_string::rfind(const charT* s, size_type pos, size_type n) const`, including C++20 `constexpr` behavior. It searches backward for exactly the first `n` pointer characters.

## Important APIs/Data Structures
The focal API is `basic_string::rfind(pointer, pos, n)`. Important values are explicit needle length `n`, explicit search position `pos`, `S::size_type` expected indexes, and `S::npos`.

## Control Flow
The helper asserts `noexcept`, compares exact results, and validates that successful matches fit wholly inside the haystack. `test0` through `test3` enumerate empty, short, medium, and long haystacks with zero-length, partial, full, and overlong bounded needles. `test_string` runs all groups for default and `min_allocator` strings, and C++20 builds also compile `static_assert(test())`.

## Dependencies
The file includes `<string>` and `<cassert>`, plus `test_macros.h` and `min_allocator.h`. It depends on libc++ macros for constexpr and `noexcept` checks.

## Integration Points
This is the bounded pointer reverse-substring overload in the `string_rfind` suite. It is the key test for non-null-terminated or length-limited needles.

## Risks
Risks include treating the pointer as null-terminated, mishandling zero-length needles, using first-match rather than last-match behavior, or accepting matches beyond the requested position. The wide case matrix targets these boundaries.

## Test/Build Signals
Passing means exact runtime indexes, valid exception specification, allocator compatibility, and C++20 constant evaluation. Failures identify a specific bounded reverse-search case.
