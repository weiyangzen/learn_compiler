# Research: sources/llvm-project/libcxx/include/__format/indic_conjunct_break_table.h

## Purpose
This generated libc++ header provides a compact lookup table for the Unicode Indic Conjunct Break property used by the C++20 format Unicode grapheme-cluster implementation. It is included by `__format/unicode.h` to implement UAX #29 GB9c behavior when estimating display width for formatted strings.

## Important APIs/Data Structures
The key public-internal API is `std::__indic_conjunct_break::__get_property(char32_t)`, which returns `__property::__Consonant`, `__Extend`, `__Linker`, or `__none`. The generated `__entries[403]` array packs each Unicode range into a `uint32_t`: bits `[0,1]` hold the property, bits `[2,10]` hold range size, and bits `[11,31]` hold the lower-bound code point.

## Control Flow
`__get_property` performs an `upper_bound` over the encoded entries using the searched code point shifted into the lower-bound position with all property and size bits set. If a candidate exists, it steps back one entry, reconstructs the range upper bound, and returns the packed property only when the code point is inside that range; otherwise it returns `__none`.

## Dependencies
The header depends on `__algorithm/upper_bound.h`, `__cstddef/ptrdiff_t.h`, `__iterator/access.h`, `__config`, and `cstdint`. It is compiled only for `_LIBCPP_STD_VER >= 20`.

## Integration Points
`__format/unicode.h` uses this table in `__extended_grapheme_cluster_break` to detect Consonant/Extend/Linker sequences for the GB9c Indic conjunct rule. That feeds `__extended_grapheme_cluster_view`, which is used by `parser_std_format_spec.h` for column-width estimation and truncation.

## Risks
The table is generated and should not be hand-edited; stale Unicode data or a wrong generator would produce subtle width and truncation bugs for Indic scripts. The bit packing is performance-sensitive and depends on entries being sorted and encoded exactly as expected by the `upper_bound` probe.

## Test/Build Signals
Relevant signals include format Unicode tests for grapheme clustering, generated-table consistency tests, and `libcxx/benchmarks/std_format_spec_string_unicode.bench.cpp`. Build coverage must include C++20-or-newer mode and `_LIBCPP_HAS_UNICODE` configurations.
