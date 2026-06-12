# Research: sources/llvm-project/libcxx/utils/generate_extended_grapheme_cluster_table.py

## Purpose

This executable Python script generates the libc++ C++ lookup table for extended grapheme cluster boundary properties used by `<format>` Unicode handling. It combines `GraphemeBreakProperty.txt` with `Extended_Pictographic` ranges from `emoji-data.txt`, then emits a compact constexpr table and lookup function.

The generated header is guarded as `_LIBCPP___FORMAT_EXTENDED_GRAPHEME_CLUSTER_TABLE_H` and defines namespace `std::__extended_grapheme_custer_property_boundary`. The namespace name contains `custer`, matching the source template.

## Important APIs and Data Structures

- `PropertyRange` records an inclusive Unicode range and property string.
- `Entry` records a lower bound, range offset, and encoded property index.
- `LINE_REGEX` parses Unicode data records with four or five hex digits, optional `..` upper bound, and a word-like property.
- `parsePropertyLine(inputLine)` converts one data line into a `PropertyRange`.
- `compactPropertyRanges(input)` merges adjacent ranges that have the same property.
- `property_ranges_to_table(ranges, props)` converts property ranges into packed table entries and splits ranges longer than the 7-bit size field.
- `generate_cpp_data(prop_name, ranges)` emits the `__property` enum, packed `__entries` array, and `__get_property` function.
- `generate_data_tables()` reads the two Unicode data files, merges relevant ranges, and returns C++ content.

Packed entries use 32 bits: bits `[0, 3]` are the property enum value, bits `[4, 10]` are the range size offset, and bits `[11, 31]` are the lower bound. The generated C++ uses `std::upper_bound` and returns `__property::__none` for code points not covered by a stored range.

## Control Flow

When run as a script, it optionally redirects stdout to a path passed as the only argument, then prints the full header template with generated content.

`generate_data_tables()` finds `data/unicode/GraphemeBreakProperty.txt` and `data/unicode/emoji-data.txt` relative to this script. It parses and compacts all grapheme break property ranges. It separately parses and compacts emoji data ranges, appends those whose property is exactly `Extended_Pictographic`, and then calls `generate_cpp_data`.

`generate_cpp_data()` derives a sorted set of property names for the enum, converts all ranges to packed entries using property indexes, and renders the generated data array. `property_ranges_to_table()` asserts that ranges do not overlap in sorted order and splits large ranges into chunks of at most 128 code points.

The generated `__get_property` function binary-searches for the last entry whose packed lower-bound field is not greater than the queried code point, validates that the code point lies inside the entry's upper bound, and returns the encoded property.

## Dependencies

The script uses Python standard library modules `io.StringIO`, `pathlib.Path`, `dataclasses.dataclass`, `typing.Optional`, `re`, and `sys`.

It depends on two local Unicode files:

- `sources/llvm-project/libcxx/utils/data/unicode/GraphemeBreakProperty.txt`
- `sources/llvm-project/libcxx/utils/data/unicode/emoji-data.txt`

The generated C++ depends on libc++ internal headers for binary search, config macros, `ptrdiff_t`, iterator access, and fixed-width integers.

## Integration Points

The generated table feeds libc++ formatting internals that need extended grapheme cluster properties to measure and process displayed Unicode clusters. It must stay aligned with generated tests from `generate_extended_grapheme_cluster_test.py`.

The generator integrates two separate Unicode data domains: UCD grapheme break properties and emoji `Extended_Pictographic` data. That cross-file merge is required for full extended grapheme cluster behavior, especially emoji ZWJ sequences.

The script's output comments mention a benchmark, `libcxx/benchmarks/std_format_spec_string_unicode.bench.cpp`, as evidence for the chosen compact packing layout.

## Risks

The generator appends `Extended_Pictographic` ranges after compacting grapheme break ranges, then sorts again in `property_ranges_to_table`. If Unicode data ever creates true overlaps between a grapheme break range and an extended pictographic range, the overlap assertion will fail. That is likely intentional, but it makes Unicode updates a generation-time validation point.

The property enum order is derived from sorted property names. The numeric encoding is internal to the generated table and enum, so it is self-consistent, but external code must not persist or assume numeric values.

The script mutates `PropertyRange.lower` while splitting large ranges. Reusing input range objects after table conversion would see modified lower bounds.

The regex accepts only four or five hex digits, which matches current consumed files here but would reject six-digit scalar values if a future input file needed them.

## Test/Build Signals

Useful validation signals include:

- `python3 -m py_compile sources/llvm-project/libcxx/utils/generate_extended_grapheme_cluster_table.py`.
- Running the generator and checking for assertion-free output.
- Diffing regenerated output against the checked-in libc++ internal header.
- Running extended grapheme cluster format tests generated from the same Unicode version.
- Testing representative properties such as `CR`, `LF`, `Control`, `Extend`, `Regional_Indicator`, `ZWJ`, Hangul `L/V/T/LV/LVT`, and `Extended_Pictographic`.
