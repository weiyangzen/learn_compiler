# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format_to.locale.pass.cpp

## Purpose
This test validates locale overloads of `std::format_to` for narrow and wide format strings. It checks that formatted output is written correctly through several output iterator categories and that the returned iterator points to the end of written output.

## Important APIs and data structures
The `test` lambda accepts expected output plus `test_format_string<CharT, Args...>`, then calls `std::format_to` with `std::locale()` against a pre-sized string iterator, a `std::list` back inserter, a `std::vector` back inserter, and a `cpp20_output_iterator<CharT*>` wrapper over a fixed array. It uses `base(it)` from `test_iterators.h` to inspect the wrapped pointer.

## Control flow
`main` runs `format_tests<char, execution_modus::partial>`, then optional narrow-to-wide and wide partial shared tests. Each shared case enters the local `test` lambda, which repeats the same expected formatting through four iterator/output-container paths. `test_exception` is a no-op because compile-time invalid format strings are handled by the corresponding verify test.

## Dependencies
The file includes `<format>`, `<algorithm>`, `<iterator>`, `<list>`, `<locale>`, `<vector>`, and test helpers `format_tests.h`, `string_literal.h`, `test_format_string.h`, and `test_iterators.h`. It requires localization support and C++20 format support.

## Integration points
This driver connects the shared top-level format matrix to locale `format_to` overloads and output iterator behavior. It verifies not just formatted content, but also API return values for direct iterators and compatibility with back-insert iterators and C++20 output iterator wrappers.

## Risks
The fixed stack buffer assumes expected output is below 4096 code units; new shared cases with larger output would need the assertion updated. Iterator-return bugs can be missed for back-inserters because only content is checked there. Locale-specific formatting itself is not deeply varied because the default locale is used.

## Test/build signals
The test is unsupported before C++20, unsupported without localization, and expected-failing when floating-point `to_chars` is unavailable. Passing means the locale `format_to` overload produces exact output and correct iterator advancement for all partial shared cases.
