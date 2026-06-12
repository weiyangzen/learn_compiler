# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/escaped_output.unicode.pass.cpp

## Purpose
This libc++ test validates C++23 debug escaped output for `std::format` character and string formatters when Unicode support is available. It checks `{:?}` behavior for `char` and `wchar_t`, including printable text, control characters, invalid UTF encodings, Unicode category-based escaping, grapheme clusters, width, alignment, precision, and the same escaped output through `format`, `format_to`, `formatted_size`, and `format_to_n`.

## Important APIs and data structures
The file defines reusable generic lambdas: `test_format`, `test_format_to`, `test_formatted_size`, and `test_format_to_n`. They accept `test_format_string<CharT, Args...>` format strings, forward arguments to the relevant `<format>` API, and compare against `std::basic_string_view<CharT>` expected output. `SV` maps string literals to the active character type with `MAKE_STRING_VIEW`. Test entry points include `test_char`, `test_string`, `test_format_functions`, `test`, `test_ill_formed_utf8`, and, depending on `TEST_SHORT_WCHAR`, UTF-16 or UTF-32 malformed-input helpers.

## Control flow
`main` runs `test<char>()`, optionally `test<wchar_t>()`, then malformed UTF tests for narrow and wide encodings. `test<CharT>` first covers single character escaping, then string escaping, then applies the same Unicode width and precision cases to four formatting APIs. The character and string sections use compile-time branches on `sizeof(CharT)`, `TEST_HAS_NO_WIDE_CHARACTERS`, and `TEST_SHORT_WCHAR` to distinguish UTF-8, UTF-16, and UTF-32 expectations.

## Dependencies
The test depends on `<format>`, standard containers and iterators, and libc++ test helpers: `test_macros.h`, `make_string.h`, `test_format_string.h`, `assert_macros.h`, and `concat_macros.h`. It conditionally includes localization support and uses `std::locale()` when localization is enabled. Lit annotations require C++23-or-newer support, Unicode support, and floating-point `to_chars` availability.

## Integration points
This file integrates with the libc++ format conformance suite as the Unicode-enabled counterpart to debug escaped-output tests. It validates implementation details shared by `std::format`, locale overloads, output iterators, size calculation, and truncating output APIs. It also exercises standard paper behavior from P2286, P2713R1, and LWG-3965 examples.

## Risks
Expected output is sensitive to Unicode classification tables, display-width decisions, and the platform `wchar_t` width. Malformed UTF handling must preserve raw code units in escaped form without accidentally normalizing or replacing data. Because the test expects exact exception-free output strings, changes in libc++ escaping policy, Unicode database updates, or debug string rules can break many cases at once.

## Test/build signals
The lit metadata marks the test unsupported before C++23, unsupported without Unicode, unsupported for a GCC always-inline issue, and expected-failing when floating-point `to_chars` is unavailable. Passing signals include exact string equality for all four top-level formatting APIs, correct iterator/result positions, and successful handling of both valid and malformed Unicode sequences.
