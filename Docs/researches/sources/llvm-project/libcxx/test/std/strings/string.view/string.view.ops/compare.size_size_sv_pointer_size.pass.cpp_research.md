# Research: sources/llvm-project/libcxx/test/std/strings/string.view/string.view.ops/compare.size_size_sv_pointer_size.pass.cpp

## Purpose

This libc++ conformance test validates the `std::basic_string_view::compare(size_type pos1, size_type n1, const charT* s, size_type n2) const` overload. It focuses on comparisons between a substring of the left-hand `basic_string_view` and an explicitly counted character sequence on the right-hand side. The explicit `n2` parameter is the key behavior under test: unlike null-terminated overloads, the right-hand comparison length is supplied directly and can be shorter than the source literal.

The test covers empty and non-empty views, `pos1` at the start, middle, end, and past the end, `n1` values shorter than, equal to, and longer than the remaining left-hand length, and `n2` values across zero, prefix, full-length, and near-full-length right-hand ranges. It also includes representative character-type and constexpr checks.

## Important APIs and Data Structures

- `std::basic_string_view<CharT>` is the left-hand type under test.
- `basic_string_view::compare(pos1, n1, s2, n2)` is the target API.
- `const CharT* s2` plus `std::size_t n2` models an explicitly bounded character range.
- `sign(int)` maps compare results to ordering categories so the test does not depend on exact integer magnitudes.
- `test1<CharT>(sv1, pos1, n1, s2, n2, expected)` performs the checked API call and exception handling.
- `test<CharT>(s1, pos1, n1, s2, n2, expected)` constructs the left `basic_string_view` from a null-terminated literal, then forwards the right pointer and count unchanged.
- `constexpr_char_traits<char>` supports the compile-time assertions near the end of `main`.

## Control Flow

`main` first calls `test0` through `test11`. These functions hold a large runtime matrix for narrow-character literals and explicit right-hand lengths. Each table entry calls `test`, which constructs `sv1` from `s1` and delegates to `test1`.

`test1` implements the validity and exception checks:

- In `TEST_HAS_NO_EXCEPTIONS` configurations, it invokes `compare` only when `pos1 <= sv1.size()`.
- Otherwise, it tries the comparison, asserts the returned ordering sign matches the expected ordering, and asserts the position was valid. If `std::out_of_range` is thrown, it asserts the position was beyond the view size.

After the broad generated-style matrix, `main` executes a smaller representative block for `char`, an optional `wchar_t` block, and C++11-or-newer blocks for wide Unicode character literals. In C++14-or-newer modes, `static_assert` checks validate constant-evaluation behavior for zero-length and one-character counted right-hand ranges.

## Dependencies

- Standard headers: `<string_view>`, `<cassert>`, and `<stdexcept>`.
- libc++ test support: `test_macros.h` for exception, wide-character, and standard-version feature macros.
- libc++ constexpr helper: `constexpr_char_traits.h`.
- Lit metadata: the `UNSUPPORTED` directive excludes unsupported non-libc++ and pre-C++17-style configurations.

## Integration Points

This file is part of the libc++ `string.view.ops` test directory and runs as a `.pass.cpp` conformance test under the lit test suite. It complements neighboring `basic_string_view::compare` tests by isolating the overload that accepts both a character pointer and a right-hand length. Its explicit-count coverage is important for implementations that route this overload through substring construction, traits comparison, or a shared internal compare helper.

The source also integrates with libc++ portability macros. It adapts automatically to exception-disabled and wide-character-disabled builds, and gates constexpr checks on the standard version expected to support constexpr `string_view` operations with the provided traits.

## Risks

- As with other compare tests, `sign` intentionally discards exact return magnitudes. This is aligned with the API contract but will not detect non-portable magnitude differences.
- No-exception builds skip invalid-position invocations, so they cannot observe the normal throwing path for `pos1 > size()`.
- The counted right-hand pointer is always backed by valid string literals; this test does not attempt null pointers, embedded nulls, or invalid ranges.
- The table is very large and regular, which makes accidental off-by-one expected values a realistic maintenance risk.
- The representative C++11-or-newer section duplicates `U` literal blocks rather than visibly separating `char16_t` and `char32_t` coverage, so future readers should verify intended character coverage before editing.
- Constexpr coverage samples only a few boundary cases and does not mirror the full runtime matrix.

## Test and Build Signals

The expected signal is successful compilation and execution as a libc++ lit `.pass.cpp` test. Runtime regressions surface as failed `assert` checks. Exception-enabled runs additionally verify that out-of-range `pos1` values throw `std::out_of_range`. Standard-mode and platform feature gates determine which character-type blocks compile. The constexpr checks fail at compile time if the counted-pointer compare overload stops being usable in constant evaluation for the tested cases.
