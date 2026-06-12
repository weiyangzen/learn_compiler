# Research: sources/llvm-project/libcxx/include/__format/width_estimation_table.h

## Purpose
This generated header supplies the Unicode code-point table used to estimate display width for formatted strings. It identifies ranges that count as width 2 under `[format.string.std]`.

## Important APIs/Data Structures
The core API is `std::__width_estimation_table::__estimated_width(char32_t)`, returning `1` or `2`. The `__entries[110]` array packs ranges of width-2 code points into `uint32_t` values using bits `[0,13]` for range size and bits `[14,31]` for lower bound. `__table_upper_bound` is the maximum packed-table code point.

## Control Flow
`__estimated_width` first rejects values above the upper bound and values below the first table range as width 1. For remaining values it probes with `upper_bound`, steps back to the candidate range, reconstructs the upper bound, and returns `2` if the code point lies in the range, otherwise `1`.

## Dependencies
It depends on `upper_bound`, iterator access, `ptrdiff_t`, `cstdint`, and `__config`, and is enabled in C++20-or-newer builds.

## Integration Points
`parser_std_format_spec.h` calls this table after consuming an extended grapheme cluster from `unicode.h`; only the first code point of the cluster is used for estimated width.

## Risks
The table is generated from Unicode data plus standard overrides, so stale data changes formatting precision and width alignment for East Asian and emoji text. The compact encoding depends on sorted ranges and the documented upper-bound invariant.

## Test/Build Signals
Signals include Unicode string formatting tests for precision and width, East Asian width cases, emoji ranges, generated-table checks, and the `std_format_spec_string_unicode` benchmark mentioned by comments.
