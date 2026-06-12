# Research: sources/llvm-project/libcxx/test/libcxx/utilities/format/format.string/format.string.std/extended_grapheme_cluster.h

## Purpose

This generated header supplies Unicode extended-grapheme-cluster test data for libc++ format string handling. It is explicitly produced by `utils/generate_extended_grapheme_cluster_test.py` and embeds Unicode data licensing text, so it is a data artifact rather than hand-maintained test logic.

## Important APIs/Data Structures

The central template is `data<CharT>`, containing `input`, `code_points`, and `breaks`. `input` is a `std::basic_string_view<CharT>`, `code_points` records the first code point of each expected extended grapheme cluster, and `breaks` records the code-unit offset of each cluster boundary.

The header defines three arrays of 1093 entries each: `data_utf8`, `data_utf16`, and `data_utf32`. The UTF-16 and UTF-32 arrays are guarded by `#ifndef TEST_HAS_NO_WIDE_CHARACTERS`, and both use `wchar_t`, relying on the consumer to select the proper array based on `sizeof(wchar_t)`.

## Control Flow

There is no executable control flow in this header. Consumers iterate the arrays and compare implementation-produced cluster boundaries against the stored expected `code_points` and `breaks`.

## Dependencies

The file depends on `<array>`, `<string_view>`, `<vector>`, and `test_macros.h`. It also depends on compiler support for universal character names in string literals and on libc++ test configuration macros for wide-character availability.

## Integration Points

The companion `extended_grapheme_cluster.pass.cpp` includes this header and feeds each `data` entry to `std::__unicode::__extended_grapheme_cluster_view`. The arrays are directly tied to libc++'s private Unicode segmentation tables and serve as a regression oracle for `<format>` display-width behavior.

## Risks

Because the file is generated, manual edits risk diverging from Unicode source data and from the generator's assumptions. The wide-character arrays are sensitive to platform `wchar_t` width; consumers must select UTF-16 or UTF-32 correctly. The test data is also version-sensitive, so changes to Unicode data tables can require regenerating the header and updating count assertions in the companion test.

## Test/Build Signals

This header is not built alone. Useful signals come from building/running `extended_grapheme_cluster.pass.cpp` under C++20 or later with Unicode support enabled. Failures usually appear as assertion mismatches in expected cluster first code points or break offsets, or as compile errors if generated literals are unsupported by the toolchain.
