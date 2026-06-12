# Research: sources/llvm-project/libcxx/test/libcxx/utilities/format/format.string/format.string.std/extended_grapheme_cluster.pass.cpp

## Purpose

This libc++ test validates the implementation of Unicode extended grapheme cluster boundaries used by format string processing. It compares libc++'s private grapheme-cluster view against generated data derived from Unicode `GraphemeBreakTest.txt`.

## Important APIs/Data Structures

The test uses `std::__unicode::__extended_grapheme_cluster_view` to consume clusters from an input range and `std::__extended_grapheme_custer_property_boundary` plus `std::__indic_conjunct_break` private tables to validate property coverage. `count_entries` decodes packed table entries and checks expected property counts with `static_assert`.

The runtime data comes from `extended_grapheme_cluster.h`, especially `data_utf8`, `data_utf16`, and `data_utf32`. Each result from `view.__consume()` is expected to expose `__code_point_` and `__last_`.

## Control Flow

Namespace-scope `static_assert`s first verify table cardinalities for grapheme and Indic conjunct break properties. The templated `test(const Data&)` then iterates every generated input, asserts that `code_points` and `breaks` have matching lengths, consumes clusters, and checks the reported first code point and end iterator.

The constexpr `test()` always runs UTF-8 data. When wide characters are available, it chooses UTF-16 data when `sizeof(wchar_t) == 2` and UTF-32 data otherwise. `main` calls `test()` at runtime; the `static_assert(test())` line is present but commented out.

## Dependencies

The file includes `<cassert>`, `<format>`, `<functional>`, and `<numeric>`, plus the generated header. It depends on private libc++ implementation namespaces and is gated by lit directives: C++20 or later only, unsupported when `libcpp-has-no-unicode`, and disabled for `GCC-ALWAYS_INLINE-FIXME`.

## Integration Points

The test exercises private Unicode machinery used by libc++ `<format>`, especially display-width and format-string parsing behavior that needs grapheme segmentation. The generated data header and table count assertions form a contract with the generated implementation tables.

## Risks

This test is tightly coupled to private table encoding, including bit masks such as `entry & 0xf` and packed length fields. Unicode data updates can legitimately change counts and generated cases. The commented `static_assert(test())` suggests constexpr execution may not currently be viable, so runtime success does not prove full constant-evaluation support.

## Test/Build Signals

Expected passing signal is clean compilation and no runtime assertions. Compile-time failures in the count assertions indicate a mismatch between table data and expected Unicode property counts. Runtime assertion failures isolate incorrect cluster start code points or boundary offsets for a specific generated entry.
