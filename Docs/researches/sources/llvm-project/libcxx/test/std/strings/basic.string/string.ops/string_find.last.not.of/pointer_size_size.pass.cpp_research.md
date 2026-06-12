# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find.last.not.of/pointer_size_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find_last_not_of(const charT* s, size_type pos, size_type n) const`, including C++20 `constexpr` behavior. It searches backward while treating only the first `n` pointer characters as the rejected set.

## Important APIs/Data Structures
The central API is `basic_string::find_last_not_of(pointer, pos, n)`. Important data includes explicit `pos`, explicit set length `n`, expected result indexes, and `S::npos`.

## Control Flow
The helper asserts the overload is `noexcept`, compares exact results, and checks successful indexes are `<= pos` and inside the string. Four test groups enumerate combinations across empty, 5-character, 10-character, and 20-character haystacks with zero and nonzero search-set lengths. `test_string` runs all groups for default and `min_allocator` strings.

## Dependencies
The file includes `<string>` and `<cassert>`, plus `test_macros.h` and `min_allocator.h`. It uses `TEST_CONSTEXPR_CXX20`, `TEST_STD_VER`, and `LIBCPP_ASSERT_NOEXCEPT`.

## Integration Points
This is the length-aware pointer overload for backward negative-membership search. It is the key conformance test for non-null-terminated or truncated rejected-set buffers.

## Risks
Ignoring `n` would conflate this overload with the null-terminated pointer overload. Backward scans also risk unsigned underflow when no character qualifies, especially around empty strings and all-rejected sets.

## Test/Build Signals
Passing means exact runtime indexes, correct `noexcept`, allocator compatibility, and C++20 constexpr evaluation. Assertion failures are usually localized to a specific position and rejected-set length.
