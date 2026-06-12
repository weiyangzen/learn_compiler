# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format_to_n.locale.pass.cpp

## Purpose
This test validates locale overloads of `std::format_to_n`. It checks that truncating output writes at most `n` code units, reports the full formatted size, returns the correct output iterator, and handles zero and negative limits.

## Important APIs and data structures
The `test` lambda calls `std::format_to_n` with `std::locale()` through different destinations: `std::list` back inserter with `n == 0`, `std::vector` back inserter with `n == 5`, `std::basic_string` back inserter with a large limit, a direct string iterator to inspect `result.out`, and a raw one-element buffer with `n == -1`. It compares `result.size` with `std::formatted_size(std::locale(), fmt, args...)` using the same difference type.

## Control flow
`main` runs `format_tests<char, execution_modus::partial>`, then optional char-to-wide and wide partial suites. For every shared formatting case, the local `test` lambda recomputes full formatted size and verifies truncated contents against the expected output prefix. `test_exception` is empty because compile-time invalid cases are handled elsewhere.

## Dependencies
The file includes `<format>`, `<algorithm>`, `<list>`, `<locale>`, `<vector>`, and helper headers `format_tests.h`, `string_literal.h`, and `test_format_string.h`. It requires localization support and C++20 format support.

## Integration points
This is the locale truncation-output driver for the shared format suite. It connects `std::format_to_n_result`, output iterator semantics, and `std::formatted_size` consistency under the same locale overload family.

## Risks
The test assumes `std::iter_difference_t<CharT*>` is signed before exercising negative `n`; unusual iterator types are not explored. It checks prefixes using expected output and `formatted_size`, so failures can stem from either formatting or size calculation. Locale-specific formatting differences are limited because the default locale is used.

## Test/build signals
The test is unsupported before C++20, unsupported without localization, and expected-failing when floating-point `to_chars` is unavailable. Passing means `format_to_n` reports the full size, writes the correct prefix for bounded output, preserves buffers for non-positive limits, and returns the correct iterator for direct destinations.
