# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format.pass.cpp

## Purpose
This is the main positive-path test for the non-locale `std::format` overloads returning `std::string` or `std::wstring`. It executes the full shared format conformance matrix with compile-time checked format strings.

## Important APIs and data structures
The `test` lambda accepts expected output, a `test_format_string<CharT, Args...>`, and forwarded arguments. It calls `std::format(fmt, args...)` and uses `TEST_REQUIRE` plus concatenated diagnostics for exact output comparison. `test_exception` is a no-op because invalid compile-time strings are expected to be ill-formed after P2216 and are tested separately.

## Control flow
`main` invokes `format_tests<char, execution_modus::full>`. If wide characters are enabled, it also runs `format_tests_char_to_wchar_t` and `format_tests<wchar_t, execution_modus::full>`. The full shared suite covers escaped braces, argument indexing, many-argument storage, strings, booleans, integers, chars, floating point, pointers, custom formatter handles, and internal buffer stress cases.

## Dependencies
The file includes `<format>`, `<cassert>`, `<vector>`, and helper headers `test_macros.h`, `format_tests.h`, `string_literal.h`, `test_format_string.h`, `assert_macros.h`, and `concat_macros.h`. It is unsupported before C++20 and carries libc++ lit annotations for known toolchain/availability conditions.

## Integration points
This driver is the central consumer of `format_tests.h` for the `std::format` API surface. It also serves as the baseline for related drivers that swap in locale overloads, output iterators, truncating output, or dynamic format strings.

## Risks
The file depends heavily on shared-header coverage, so behavior changes in `format_tests.h` alter this test's scope. Its no-op exception path means compile-time invalid cases must remain covered by `format.verify.cpp`. Floating-point output expectations are especially sensitive to `to_chars` implementation details and platform support.

## Test/build signals
Passing means full shared-format output expectations match for supported narrow and wide character overloads. Lit gates exclude pre-C++20 modes and expected-fail environments lacking floating-point `to_chars`.
