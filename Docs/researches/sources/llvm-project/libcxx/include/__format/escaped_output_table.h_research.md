# Research: sources/llvm-project/libcxx/include/__format/escaped_output_table.h

## Purpose
This generated header provides the Unicode lookup table used by C++23 format debug-string escaping. It answers whether a valid Unicode scalar value belongs to a separator or other general-category class that must be escaped when formatting strings and characters in debug mode.

## Important APIs/Data Structures
- `std::__escaped_output_table::__entries` is a sorted packed range table with 735 `uint32_t` entries.
- `std::__escaped_output_table::__needs_escape(char32_t)` is the sole query API.
- Each table entry stores a range size in bits `[0, 13]` and a lower-bound code point in bits `[14, 31]`.
- The header is guarded by `_LIBCPP_STD_VER >= 23` and is marked as generated from `utils/generate_escaped_output_table.py`.

## Control Flow
`__needs_escape` first special-cases the high Unicode gap near variation selectors and the final reserved/noncharacter area to avoid a much larger table. For normal code points it performs `std::upper_bound` over packed entries using the searched code point shifted into the lower-bound field with size bits set. It then steps back one range, reconstructs that range's upper bound, and returns whether the code point falls within it.

## Dependencies
The implementation depends on `upper_bound`, iterator `begin`/`end`, `ptrdiff_t`, `uint32_t`, libc++ configuration macros, and Unicode data generated from `DerivedGeneralCategory.txt`. It does not depend on formatter state directly.

## Integration Points
This table is consumed by the escaped output machinery used by debug formatting for strings and characters. It complements the extended grapheme cluster and width-estimation tables that decide how Unicode text is parsed, escaped, and measured.

## Risks
The table is generated data, so manual edits risk desynchronizing it from Unicode source files and the generator's packing assumptions. The packing scheme assumes searched code points fit the documented bit layout and that callers pass valid Unicode code points. Updating Unicode versions can change range coverage and therefore observable debug-format escaping.

## Test/Build Signals
Build coverage requires C++23 format support. Useful tests include debug formatting of control characters, separators, private-use/unassigned code points, variation selectors in the special high gap, and code points above the table cutoff. Regenerating the table should produce deterministic diffs and preserve binary-search ordering.
