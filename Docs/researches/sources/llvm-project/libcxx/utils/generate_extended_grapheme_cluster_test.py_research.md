# Research: sources/llvm-project/libcxx/utils/generate_extended_grapheme_cluster_test.py

## Purpose

This executable Python script generates a libc++ C++ test-data header from Unicode's `GraphemeBreakTest.txt`. The generated header contains arrays of input strings, expected first code points, and expected break offsets for UTF-8, UTF-16, and UTF-32-style test views used by libc++ extended grapheme cluster tests.

The output is a complete C++ header guarded as `LIBCXX_TEST_STD_UTILITIES_FORMAT_FORMAT_STRING_FORMAT_STRING_STD_EXTENDED_GRAPHEME_CLUSTER_H`.

## Important APIs and Data Structures

- `BreakTestItem` is a dataclass containing parsed code points, an escaped C++ string literal payload, and break offsets for UTF-8, UTF-16, and UTF-32 code units.
- `CommentLine` and `EOF` are marker classes present in the file but not used by the parser flow shown here.
- `parseBreakTestLine(input)` reads one logical grapheme break test line from a text stream and returns a `BreakTestItem` or `None` at end of file.
- `lineToCppDataLineUtf8`, `lineToCppDataLineUtf16`, and `lineToCppDataLineUtf32` render one parsed item into C++ aggregate initialization rows.
- `generate_all()` reads `GraphemeBreakTest.txt`, parses all non-empty test cases, and fills the C++ header template.

The generated C++ defines a template `data<CharT>` with `input`, `code_points`, and `breaks` members, plus `std::array` instances named `data_utf8`, `data_utf16`, and `data_utf32`.

## Control Flow

When run directly, the script optionally redirects stdout to a provided output path and prints `generate_all()`.

`generate_all()` locates `data/unicode/GraphemeBreakTest.txt` relative to the script. It repeatedly calls `parseBreakTestLine(file)` until it returns `None`, appending only parsed lines whose `encoded` string is non-empty. It then formats all rows into the C++ template.

`parseBreakTestLine()` reads character by character. A division sign marks a grapheme cluster break; when a pending code point exists, the parser records that code point and current UTF-8/UTF-16/UTF-32 code-unit offsets. A multiplication sign marks no break. Hex tokens are parsed as Unicode code points, appended to the escaped string as `\UXXXXXXXX`, and used to advance code-unit counters. A `#` comment or newline ends the current test case, while end of file returns `None`.

## Dependencies

The script uses standard Python modules `pathlib.Path`, `dataclasses.dataclass`, `dataclasses.field`, `typing.Optional`, `typing.TextIO`, and `sys`.

It depends on local Unicode test data at `sources/llvm-project/libcxx/utils/data/unicode/GraphemeBreakTest.txt`. The generated C++ header depends on `<array>`, `<string_view>`, `<vector>`, and libc++ test support header `test_macros.h`.

Python's Unicode encoding behavior is used to compute the number of UTF-8, UTF-16, and UTF-32 code units for each code point.

## Integration Points

The generated header integrates with libc++ tests for format string extended grapheme cluster behavior. It should be regenerated alongside `generate_extended_grapheme_cluster_table.py` output so implementation tables and conformance data use the same Unicode version.

The generated `data_utf16` and `data_utf32` arrays are guarded by `#ifndef TEST_HAS_NO_WIDE_CHARACTERS`, because both currently use `wchar_t` literals and depend on platform wide-character support. The comments distinguish UTF-16 and UTF-32 by code-unit offsets, even though the generated type is `wchar_t` in both arrays.

## Risks

The parser uses `assert` for format expectations after division and multiplication signs and when encountering unexpected characters. Running Python with optimizations could remove these assertions, so malformed input might fail less clearly.

The script assumes every code point token can be represented through Python `chr(i)` and encoded in UTF-8/UTF-16/UTF-32. That is appropriate for Unicode scalar test data, but invalid scalar values would fail.

The generated UTF-16 and UTF-32 literals both use `L"..."`, so correctness depends on how the consuming tests interpret `wchar_t` width on the target platform. The offsets are generated separately, but platform assumptions need test coverage.

`CommentLine` and `EOF` are unused, which may confuse maintainers into expecting a tokenized parser that is not actually present.

## Test/Build Signals

Useful validation signals include:

- `python3 -m py_compile sources/llvm-project/libcxx/utils/generate_extended_grapheme_cluster_test.py`.
- Running the generator against the local `GraphemeBreakTest.txt` and confirming non-empty arrays are produced.
- Compiling libc++ tests that include the generated header.
- Running format extended grapheme cluster tests on platforms with and without wide-character support.
- Spot-checking cases containing combining marks, zero-width joiners, regional indicators, Hangul sequences, and supplementary-plane characters to verify code-unit break offsets.
