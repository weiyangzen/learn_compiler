# Research: sources/llvm-project/libcxx/utils/generate_escaped_output_table.py

## Purpose

This executable Python script generates a libc++ C++ header table for deciding whether a Unicode code point must be escaped in C++23 `<format>` debug string output. It implements the `[format.string.escaped]` rule that characters whose Unicode general category is Separator (`Z*`) or Other (`C*`) need escaping, with special manual handling for large unallocated ranges near the end of Unicode space.

The generated output is a complete header guarded as `_LIBCPP___FORMAT_ESCAPED_OUTPUT_TABLE_H`, containing namespace `std::__escaped_output_table` and a constexpr lookup function `__needs_escape(char32_t)`.

## Important APIs and Data Structures

- `PropertyRange` records an inclusive Unicode range and its general category property.
- `Entry` records a lower bound and offset used for packed table entries.
- `LINE_REGEX` parses data lines from `DerivedGeneralCategory.txt`.
- `filterGeneralProperty(element)` keeps only general categories in Separator and Other groups: `Zs`, `Zl`, `Zp`, `Cc`, `Cf`, `Cs`, `Co`, and `Cn`.
- `parsePropertyLine(inputLine)` parses one Unicode data line into a `PropertyRange`.
- `compactPropertyRanges(input)` merges overlapping or consecutive filtered ranges, concatenating property names for debugging comments.
- `property_ranges_to_table(ranges)` converts ranges into packed `Entry` records, splitting any range longer than the 14-bit size field.
- `generate_cpp_data(ranges, unallocated, gap_lower, gap_upper)` renders the constexpr table and lookup function.
- `generate_data_tables()` reads Unicode data and returns generated C++ content.

Packed entries use 32 bits: bits `[0, 13]` are the range size offset, and bits `[14, 31]` are the lower bound. The generated C++ uses `std::upper_bound` over sorted packed entries.

## Control Flow

When run directly, the script optionally redirects stdout to the file named by its sole command-line argument, then prints `TABLES_HPP_TEMPLATE` filled with `generate_data_tables()`.

`generate_data_tables()` locates `data/unicode/DerivedGeneralCategory.txt` next to the script, parses all matching Unicode property lines, filters to categories that require escaping, sorts and compacts the ranges, and validates the final two large ranges with assertions. It removes those two final ranges from the table and passes their boundary values to `generate_cpp_data` so the generated C++ can handle them with explicit comparisons.

`generate_cpp_data()` converts the remaining compacted ranges into packed table entries. `__needs_escape` first checks the manually excluded gap, then checks the final unallocated area, then binary-searches the table to decide whether the code point lies within a stored range.

## Dependencies

The script uses standard Python modules `io.StringIO`, `pathlib.Path`, `dataclasses.dataclass`, `typing.Optional`, `re`, and `sys`.

It depends on the local Unicode data file `sources/llvm-project/libcxx/utils/data/unicode/DerivedGeneralCategory.txt`. The generated C++ header depends on libc++ internal headers for `upper_bound`, namespace/config macros, `ptrdiff_t`, iterator access, and `uint32_t`.

## Integration Points

The output integrates with libc++ `<format>` implementation internals for C++23 escaped debug string formatting. The generated namespace and function name are part of that internal contract: callers expect `std::__escaped_output_table::__needs_escape`.

The script is related to the extended grapheme cluster table generator because both generate compact Unicode lookup tables used by formatting. The comments explicitly compare this table to `__extended_grapheme_custer_property_boundary::__entries`.

The hard-coded assertion values are tied to Unicode 15.1-era layout comments. Updating Unicode data may require updating both the assertions and the libc++ test named in the script comments.

## Risks

The generator mutates `PropertyRange` objects while splitting ranges in `property_ranges_to_table`, which is fine for one-shot generation but risky if callers reuse the input ranges afterward.

The packed format assumes `x.lower + x.offset < 0x3FFFF`, so it relies on the manual tail handling to avoid full 21-bit Unicode lower bounds in table entries. If Unicode data changes invalidate the asserted tail structure, generation fails or requires a new packing strategy.

The filename-local typo `derived_general_catagory_path` is harmless but makes maintenance searches easier to miss. More importantly, the script's semantics depend on exact Unicode category names and on comments matching the expected standards wording.

## Test/Build Signals

Useful validation signals include:

- `python3 -m py_compile sources/llvm-project/libcxx/utils/generate_escaped_output_table.py`.
- Running the script and confirming it exits without assertion failures.
- Diffing regenerated output against the checked-in libc++ header expected by the build.
- Running libc++ format tests, especially `libcxx/test/libcxx/utilities/format/format.string/format.string.std/escaped_output.pass.cpp`.
- Checking representative code points for each filtered category, the manually handled gap, the final unallocated range, and ordinary printable characters that should not be escaped.
