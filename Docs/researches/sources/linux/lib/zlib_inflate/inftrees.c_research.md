# Research: sources/linux/lib/zlib_inflate/inftrees.c

## Purpose
`inftrees.c` builds efficient decode tables from canonical Huffman code lengths for dynamic DEFLATE blocks and code-length alphabets.

## Important APIs/Data Structures
- Public internal API: `zlib_inflate_table(codetype type, unsigned short *lens, unsigned codes, code **table, unsigned *bits, unsigned short *work)`.
- Uses `code` entries with `op`, `bits`, and `val` fields.
- Static base/extra tables map length codes and distance codes to DEFLATE base values and extra-bit counts.
- Local `count[]` and `offs[]` arrays count lengths and sort symbols by length.

## Control Flow
The function counts code lengths, bounds the requested root table bits to the min/max lengths, validates over-subscribed or incomplete code sets, sorts symbols by length, selects base/extra interpretation for code type, and fills root and sub-tables by backwards-incrementing canonical Huffman codes. It creates invalid markers for missing entries and advances `*table` past used entries.

## Dependencies
It includes `<linux/zutil.h>` and `inftrees.h`. It relies on caller-provided `work` and table arenas sized according to `ENOUGH` and `MAXD`.

## Integration Points
`inflate.c` calls this function for code-length tables, literal/length tables, and distance tables while parsing dynamic blocks. `inffast.c` and the slow decode loop then consume the generated tables.

## Risks
Table-space accounting is critical; returning `+1` signals that `ENOUGH` was insufficient for a worst case. Invalid or incomplete code-length sets must be rejected early to avoid decode-table overrun or bad table links. Root/sub-table bit calculations are subtle and must match DEFLATE's reversed bit order.

## Test/Build Signals
Dynamic-block decompression tests cover normal tables. Fuzz/corruption tests should hit over-subscribed, incomplete, empty, too-large, and invalid distance/literal tables. Build coverage is part of `CONFIG_ZLIB_INFLATE`.
