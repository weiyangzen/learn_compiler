# Research: sources/llvm-project/libcxx/test/std/strings/string.view/string.view.ops/compare.size_size_sv.pass.cpp

## Purpose

This libc++ conformance test validates the `std::basic_string_view::compare(size_type pos1, size_type n1, basic_string_view str) const` overload. It exercises substring comparison where the left-hand view is clipped by `pos1` and `n1`, while the right-hand operand is another `basic_string_view` constructed from a null-terminated literal. The cases cover empty strings, equal prefixes, shorter and longer right-hand operands, positions at the end of the view, positions past the end, and lexicographic mismatches such as `"ABCde"` versus `"abcde"`.

The test is disabled for non-libc++ standard libraries in C++03, C++11, and C++14 modes because `string_view` is not available there under the tested configuration. Within libc++ test coverage, it confirms both runtime behavior and selected constexpr behavior.

## Important APIs and Data Structures

- `std::basic_string_view<CharT>` is the primary type under test.
- `basic_string_view::compare(pos1, n1, sv2)` is the target API.
- `sign(int)` normalizes implementation-specific comparison magnitudes into `-1`, `0`, or `1`, so assertions depend only on comparison ordering.
- `test1<CharT>(sv1, pos1, n1, sv2, expected)` invokes the compare overload and verifies either the comparison sign or out-of-range behavior.
- `test<CharT>(s1, pos1, n1, s2, expected)` adapts raw string literals into `basic_string_view` values before forwarding to `test1`.
- `constexpr_char_traits<char>` is used in the final static assertions to prove the overload can participate in constant evaluation.

## Control Flow

The helper layer is shallow. `main` calls `test0`, `test1`, and `test2`, each of which contains a large table of runtime cases for ordinary narrow-character string literals. Every case flows through `test`, which builds `sv1` and `sv2`, then calls `test1`.

`test1` has two control paths:

- When exceptions are disabled with `TEST_HAS_NO_EXCEPTIONS`, it only calls `compare` for valid positions, i.e. `pos1 <= sv1.size()`.
- When exceptions are enabled, it attempts the comparison and asserts that successful calls used a valid position; if `std::out_of_range` is caught, it asserts that `pos1 > sv1.size()`.

After the broad narrow-character table, `main` runs smaller smoke sets for `char`, optionally `wchar_t`, and in C++11-or-newer modes `char16_t` and `char32_t`. In C++14-or-newer modes, it also performs `static_assert` checks with a custom constexpr traits type.

## Dependencies

- Standard headers: `<string_view>`, `<cassert>`, and `<stdexcept>`.
- libc++ test support: `test_macros.h` for feature macros such as `TEST_HAS_NO_EXCEPTIONS`, `TEST_HAS_NO_WIDE_CHARACTERS`, and `TEST_STD_VER`.
- libc++ constexpr support: `constexpr_char_traits.h`.
- The test depends on libc++ lit annotations through the top-of-file `UNSUPPORTED` directive.

## Integration Points

This file belongs to the libc++ string-view operation test suite under `test/std/strings/string.view/string.view.ops`. It integrates with the libc++ lit test runner as a `.pass.cpp` test: the expected outcome is successful compilation and execution. The overload under test is one member of the `basic_string_view::compare` overload family, so it complements nearby tests for pointer, pointer-and-count, and substring-to-substring compare variants.

The character-type blocks integrate with libc++ feature configuration. `wchar_t` cases are omitted when wide characters are unavailable, and UTF character literal cases only compile in language modes that support them.

## Risks

- The expected comparison values are treated only by sign, which is correct for the standard contract but means the test intentionally does not constrain exact return magnitudes.
- Invalid-position testing differs by exception availability. In no-exception configurations, invalid cases are skipped rather than checking a failure mode.
- The generated-style matrix is dense and repetitive, so manual edits can easily introduce a mismatched expected sign that is hard to spot by inspection.
- The C++11-or-newer section appears to use `u` and `U` literals, but there is no explicit `char8_t`/`u8` coverage in this file.
- The constexpr block is a small sample rather than a full constexpr version of the runtime matrix.

## Test and Build Signals

The primary signal is that this `.pass.cpp` file compiles and runs successfully under libc++'s lit harness in supported standard modes. Runtime failures appear as failed `assert` checks, while constexpr regressions appear as compile-time `static_assert` failures. Builds with exceptions enabled also signal correct `std::out_of_range` behavior for `pos1 > size()`. Builds with exceptions disabled only verify valid-position comparisons.
