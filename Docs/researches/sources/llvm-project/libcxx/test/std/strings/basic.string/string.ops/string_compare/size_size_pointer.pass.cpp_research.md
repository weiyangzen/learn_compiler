# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_compare/size_size_pointer.pass.cpp

## Purpose

This libc++ conformance test validates `basic_string::compare(size_type pos, size_type n1, const charT* s) const`, marked by the file comment as `constexpr` since C++20. It checks that comparing a substring of the receiver against a null-terminated character pointer returns the expected ordering sign, including empty strings, substring lengths that exceed the remaining receiver length, exact end positions, and out-of-range positions.

The test is written as a generic template over string type `S` so the same cases cover `std::string` and, in C++11 and later, `std::basic_string<char, std::char_traits<char>, min_allocator<char>>`.

## Important APIs/Data Structures

- `sign(int x)`: normalizes any compare result or expected integer to `-1`, `0`, or `1`, because the standard only specifies the sign of `compare`, not exact magnitudes.
- `test(const S& s, S::size_type pos1, S::size_type n1, const S::value_type* str, int x)`: central assertion helper. For valid `pos1`, it calls `s.compare(pos1, n1, str)` and compares signs. For invalid `pos1`, it checks for `std::out_of_range` when exceptions are enabled and the evaluation is runtime.
- `test0<S>()`, `test1<S>()`, and `test2<S>()`: dense hand-authored tables over source strings of lengths 0, 5, 10, and 20, pointer arguments `""`, `"abcde"`, `"abcdefghij"`, and `"abcdefghijklmnopqrst"`, multiple start positions, and multiple requested substring lengths.
- `test_string<S>()`: groups the three table functions for one string type.
- `test()`: runs `test_string` for the supported string instantiations and returns `true` for C++20 constexpr validation.

## Control Flow

The test starts in `main`, calls `test()` at runtime, and under `TEST_STD_VER > 17` also `static_assert(test())`. `test()` invokes `test_string<std::string>()` unconditionally and adds the `min_allocator` string instantiation when `TEST_STD_VER >= 11`.

Each table entry eventually reaches `test`. If `pos1 <= s.size()`, the compare overload is invoked and only the ordering sign is asserted. If `pos1 > s.size()`, the runtime exception path expects `std::out_of_range`; this path is skipped under constant evaluation because throwing is not tested there.

## Dependencies

- Standard headers: `<string>`, `<stdexcept>`, and `<cassert>`.
- libc++ test support: `min_allocator.h` for allocator coverage and `test_macros.h` for `TEST_CONSTEXPR_CXX20`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, `TEST_IGNORE_NODISCARD`, and `TEST_STD_VER`.
- The source depends on the behavior of `char_traits<char>` through the default `std::string` instantiation and through the explicit `basic_string` instantiation using `min_allocator`.

## Integration Points

This file is part of the libc++ string operation conformance suite under `string.ops/string_compare`. It complements neighboring tests for other `compare` overloads, especially the overloads taking `(pos, n, const charT*, n2)` and `(pos, n, const basic_string&)`.

The test integrates with the libc++ lit test runner as a `.pass.cpp` file: successful compilation and execution indicate conformance for this overload. In C++20-and-newer modes, the `static_assert(test())` integration also verifies that the overload can be evaluated in constant expressions.

## Risks

- The expected values in the tables are not required exact implementation return values; the `sign` helper intentionally avoids over-constraining. Any future edit that compares raw values would make the test non-portable.
- The pointer overload uses null-terminated character arrays, so the comparison length on the right side is determined by `traits::length(str)`. This differs from the pointer-plus-size overload and must not be conflated with it.
- Out-of-range behavior is only checked at runtime with exceptions enabled. Builds with `TEST_HAS_NO_EXCEPTIONS` skip that negative-path assertion.
- The `pos == size()` cases are valid and compare an empty substring. The `pos == size() + 1` cases are invalid and should throw at runtime; this boundary is central to the test.

## Test/Build Signals

- Runtime pass signal: all `assert` calls succeed and `main` returns `0`.
- C++20+ compile-time pass signal: `static_assert(test())` compiles, proving the exercised overload path is constexpr-capable for the table cases.
- C++11+ allocator signal: the same test cases compile and pass for the `min_allocator`-backed `basic_string`.
- Exception signal: when exceptions are available, invalid `pos1` calls throw `std::out_of_range` instead of returning normally.
