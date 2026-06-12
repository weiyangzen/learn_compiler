# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_replace/size_size_pointer_size.pass.cpp

## Purpose

This libc++ conformance test verifies `basic_string::replace(size_type pos, size_type n1, const charT* s, size_type n2)`, marked `constexpr` since C++20. It focuses on the overload that replaces a selected range with exactly `n2` characters from a character pointer, so embedded length control is tested independently from null termination.

## Important APIs and Data Structures

- The tested API is `s.replace(pos, n1, str, n2)`.
- `std::basic_string` is tested through `std::string`, `std::basic_string<char, std::char_traits<char>, min_allocator<char>>`, and the same shape with `safe_allocator<char>`.
- The templated `test<S>` helper stores the original size and original string, performs the operation when the position is valid, and validates the result.
- The replacement length is `n2`, not `traits_type::length(str)`, which is the key semantic difference from the pointer-only overload.
- The test uses many `TEST_CONSTEXPR_CXX20 bool testN()` functions (`test0` through `test11`) to split a large cross-product of positions, erase counts, source buffers, and source lengths into manageable constexpr functions.

## Control Flow

`test<S>` branches on whether `pos <= old_size`. In the valid branch it calls `replace(pos, n1, str, n2)`, asserts libc++ string invariants, compares the full string to the expected value, checks the size formula using `xlen = min(n1, old_size - pos)` and `rlen = n2`, then validates ASan string annotations.

In the invalid branch, when exceptions are available and the code is not being constant-evaluated, the helper expects `std::out_of_range` and confirms the input string remains unchanged. The case tables then systematically cover empty strings, 5-character strings, 10-character strings, and 20-character strings; positions at the beginning, middle, end, and one past valid bounds; erase lengths below, at, and beyond the remaining suffix; and replacement lengths from zero through the full source length.

`test<S>()` invokes all twelve case groups and repeats them as `static_assert` in C++20 or newer. `main` applies this to the normal and allocator-specialized string types.

## Dependencies

- Standard headers: `<string>`, `<stdexcept>`, `<algorithm>`, and `<cassert>`.
- libc++ support headers: `test_macros.h`, `min_allocator.h`, and `asan_testing.h`.
- libc++ implementation diagnostics through `LIBCPP_ASSERT(s.__invariants())`.
- Runtime exception support is conditional on `TEST_HAS_NO_EXCEPTIONS`, and constexpr checks are conditional on `TEST_STD_VER > 17`.

## Integration Points

This is the overload-specific test for counted pointer replacement in the broader `string_replace` suite. It integrates with libc++'s generated-style string modifier coverage and complements the null-terminated pointer test by proving that `n2` controls the inserted range even when the source buffer contains more characters.

Allocator variants connect the modifier to allocation and storage behavior under non-default allocators. ASan checks connect replacement to annotated string storage correctness. The constexpr path integrates the same behavior with C++20 compile-time string mutation support.

## Risks

- The test assumes every requested `n2` is within the literal buffer supplied by the test case; it does not cover invalid source pointer ranges.
- The huge explicit matrix is strong coverage but hard to audit manually, and expected-string drift is the main maintenance risk.
- Because throwing behavior is intentionally excluded from constant evaluation, invalid-position coverage is runtime-only.
- The file tests `char` strings only; character type differences are left to other tests.

## Test and Build Signals

Passing this file signals that the counted pointer overload correctly erases clipped ranges, inserts exactly `n2` source characters, preserves unchanged strings on `out_of_range`, works with libc++ allocator test types, maintains internal invariants, preserves ASan annotations, and supports valid replacements in C++20 constexpr evaluation. Build or assertion failures narrow naturally to pointer-count length handling, range clipping, allocator storage movement, exception safety, or constexpr support.
