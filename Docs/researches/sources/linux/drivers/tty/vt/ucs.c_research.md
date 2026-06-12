# Research: sources/linux/drivers/tty/vt/ucs.c

## Purpose

`ucs.c` provides Unicode helper functions for the virtual terminal. It answers whether a code point is zero-width or double-width, recomposes base-plus-combining-mark pairs into precomposed BMP characters, and provides simple fallback substitutions when a glyph is not available in the current console font.

The file is intentionally table-driven: generated headers supply width ranges, recomposition entries, and fallback mappings, while `ucs.c` provides binary-search lookup logic.

## Important APIs and Data Structures

- Interval structs:
  - `struct ucs_interval16 { u16 first, last; }`
  - `struct ucs_interval32 { u32 first, last; }`
- Width APIs:
  - `ucs_is_zero_width(u32 cp)`
  - `ucs_is_double_width(u32 cp)`
- Recomposition:
  - `struct ucs_recomposition { u16 base, mark, recomposed; }`
  - `ucs_recompose(u32 base, u32 mark)`
  - `struct compare_key`
- Fallback lookup:
  - `struct ucs_page_desc`: page index, count, and start offset into the entry table.
  - `struct ucs_page_entry`: per-page offset and fallback byte/range marker.
  - `ucs_get_fallback(u32 cp)`

The included generated headers are `ucs_width_table.h`, `ucs_recompose_table.h`, and `ucs_fallback_table.h`.

## Control Flow

Width lookup uses `UCS_IS_BMP()` to choose the 16-bit or 32-bit range table. `cp_in_range16()` and `cp_in_range32()` first reject code points outside the first/last generated range, then call `__inline_bsearch()` with interval comparators that return equality when the key falls inside a range.

`ucs_recompose()` rejects values outside generated min/max base and mark bounds, builds a `compare_key`, and binary-searches `ucs_recomposition_table` sorted by base and mark. It returns the recomposed code point or zero.

`ucs_get_fallback()` supports only BMP input. It first handles fullwidth ASCII programmatically for `0xFF01..0xFF5E`. Otherwise it computes a high-byte page and low-byte offset, binary-searches `ucs_fallback_pages`, then searches that page's slice of `ucs_fallback_entries`. Range entries use `UCS_PAGE_ENTRY_RANGE_MARKER` and the next entry as the actual fallback.

## Dependencies

- Kernel helpers: `ARRAY_SIZE`, `__inline_bsearch()`, fixed-width integer types, and min/max support.
- Generated headers produced elsewhere in the VT source tree.
- `vt.c` consumes all three exported helper categories in the Unicode console write path.
- Consolemap conversion functions are not called directly here, but fallback results are later mapped to glyphs through consolemap APIs in `vt.c`.

## Integration Points

- `vt.c::vc_process_ucs()` calls `ucs_is_double_width()`, `ucs_is_zero_width()`, and `ucs_recompose()` to determine screen cell behavior for Unicode input.
- `vt.c::vc_get_glyph()` calls `ucs_get_fallback()` when `conv_uni_to_pc()` cannot map a code point to the active console font.
- The generator scripts for width and recomposition tables must preserve sort order and struct compatibility expected by this file.
- The fallback table must keep page descriptors and entries sorted for binary search.

## Risks

- `cp_in_range16()` and `cp_in_range32()` index `ranges[0]` and `ranges[size - 1]`; generated arrays must never be empty.
- Recomposition only stores BMP values in `u16`, so non-BMP canonical recompositions are not represented.
- `ucs_get_fallback()` stores fallback values as `u8`, so substitutions are intentionally simple ASCII-like results.
- The fallback range search relies on a marker entry followed by a second entry, so malformed generated data could produce incorrect reads.
- Width policy changes require regenerating `ucs_width_table.h`; stale generated data can cause terminal column drift.

## Test and Build Signals

- Build signal: `ucs.o` compiles after generated headers are present and struct declarations match table declarations.
- Runtime signals are visible through VT rendering of combining marks, zero-width modifiers, VS16 behavior, double-width emoji/CJK characters, and missing-glyph fallback.
- Useful targeted checks include `ucs_recompose('e', COMBINING ACUTE) -> e-acute`, fullwidth ASCII fallback to ASCII, and no fallback for non-BMP input.
- Binary-search correctness depends on sorted generated tables; any generator or manual table edits should be checked for monotonic order.
