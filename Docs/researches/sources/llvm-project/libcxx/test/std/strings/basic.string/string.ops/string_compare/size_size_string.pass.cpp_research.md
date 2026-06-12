# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_compare/size_size_string.pass.cpp

## Purpose

This libc++ conformance test validates `basic_string::compare(size_type pos1, size_type n1, const basic_string& str) const`, marked by the file comment as `constexpr` since C++20. It compares substrings of the receiver against whole `basic_string` objects.

The test verifies sign-correct comparison results for empty strings, short strings, medium strings, long strings, substring lengths that exceed the remaining receiver size, positions at the end of the receiver, and positions beyond the end. It also includes a targeted LWG 2946 regression check for overload resolution with a braced initializer argument.

## Important APIs/Data Structures

- `sign(int x)`: canonicalizes compare results to sign-only values.
- `test(const S& s, S::size_type pos1, S::size_type n1, const S& str, int x)`: shared helper that calls `s.compare(pos1, n1, str)` for valid positions and checks `std::out_of_range` for invalid positions in runtime exception-enabled builds.
- `test0<S>()`, `test1<S>()`, and `test2<S>()`: table functions returning `bool` for runtime and constexpr use. They exercise `S("")`, `S("abcde")`, `S("abcdefghij")`, and `S("abcdefghijklmnopqrst")` as both receivers and right-hand strings.
- `test<S>()`: runs all three table functions and, in C++20+ modes, `static_assert`s each table function.
- LWG 2946 block in `main`: constructs `std::string s = " !"` and asserts `s.compare(0, 1, {"abc", 1}) < 0`, checking that braced initializer use resolves correctly for this compare family.

## Control Flow

`main` calls `test<std::string>()`. In C++11 and later, it also calls `test` for a `min_allocator`-backed `basic_string` and runs the LWG 2946 regression block.

For each string type, `test<S>()` runs `test0`, `test1`, and `test2`. In C++20+ builds it separately static-asserts those same functions. Each table entry delegates to `test`, which either asserts the sign of `s.compare(pos1, n1, str)` for valid positions or verifies `std::out_of_range` for invalid positions when that runtime path is enabled.

## Dependencies

- Standard headers: `<string>`, `<stdexcept>`, and `<cassert>`.
- libc++ test support: `test_macros.h` and `min_allocator.h`.
- Macros from `test_macros.h`: `TEST_CONSTEXPR_CXX20`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, `TEST_IGNORE_NODISCARD`, and `TEST_STD_VER`.
- The test depends on standard `basic_string` construction from string literals for the right-hand `S` objects in the table and on initializer-list overload behavior for the LWG 2946 check.

## Integration Points

This file is one member of the libc++ `string_compare` overload suite. It mirrors the pointer overload tables but uses `basic_string` objects as the comparison operand, making it important for overload selection and allocator-independent string behavior.

The `.pass.cpp` file integrates with libc++'s compile-and-run test harness. C++20+ modes also use compile-time integration through per-table `static_assert`s. The LWG 2946 block integrates a resolved Library Working Group issue into the normal regression suite.

## Risks

- Expected comparison magnitudes in the tables are illustrative; only signs are asserted. Replacing sign checks with exact values would over-specify implementation behavior.
- The right-hand operand is a whole string object. This differs from the pointer-plus-size overload, where the supplied length can select a prefix of the literal.
- Invalid-position exception checks are conditional on exception support and runtime evaluation.
- Braced initializer overload resolution is subtle. The LWG 2946 check protects against regressions where `{"abc", 1}` might bind incorrectly or become ambiguous.
- Allocator coverage is limited to `min_allocator` in C++11+ modes; it is intended as conformance signal rather than exhaustive allocator behavior coverage.

## Test/Build Signals

- Runtime pass signal: all table assertions pass for `std::string` and, where enabled, for the `min_allocator` string.
- C++20+ compile-time pass signal: `static_assert(test0<S>())`, `static_assert(test1<S>())`, and `static_assert(test2<S>())` compile for each instantiated string type.
- Exception signal: with exceptions enabled, invalid `pos1` values throw `std::out_of_range`.
- Regression signal: in C++11+ modes, the LWG 2946 assertion confirms correct comparison behavior for the braced initializer argument.
