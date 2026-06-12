# Research: sources/linux/fs/nls/nls_cp862.c

## Purpose
This file provides the Linux NLS table for code page 862, a Hebrew DOS charset. It supports conversion between stored CP862 bytes and Unicode, exact Unicode-to-CP862 export, and byte case maps for filesystem names that use this charset.

## Important APIs/Data Structures
- `charset2uni[256]` maps CP862 bytes to Unicode, including ASCII, Latin symbols, Hebrew letters, math/symbol entries, and box-drawing characters.
- Reverse lookup pages `page00`, `page01`, `page03`, `page05`, `page20`, `page22`, `page23`, and `page25` cover the Unicode ranges represented by this codepage, including Hebrew page `0x05`.
- `page_uni2charset[256]` maps Unicode high bytes to the reverse pages.
- `charset2lower[256]` and `charset2upper[256]` are byte case maps; Hebrew letters themselves do not have uppercase/lowercase pairs, but ASCII and other supported letters still use the tables.
- `table` registers charset `"cp862"` with `uni2char()` and `char2uni()`.

## Control Flow
Module initialization calls `register_nls(&table)`. `uni2char()` validates output space, selects a reverse page from the Unicode high byte, and writes one CP862 byte when the selected low-byte entry is nonzero. Unsupported code points return `-EINVAL`; no output space returns `-ENAMETOOLONG`.

`char2uni()` performs a single-byte forward lookup through `charset2uni` and rejects zero. `exit_nls_cp862()` unregisters the table when the module is removed.

## Dependencies
The file depends on Linux module infrastructure, NLS table definitions and registration functions, and errno constants. The generated comment documents exact Unicode-to-charset reverse mappings.

## Integration Points
The integration surface is the registered `cp862` NLS table. Filesystems that need Hebrew DOS filename support can request this charset for import/export conversion and use the byte case tables for lookup behavior. Module metadata describes it as `NLS Codepage 862 (Hebrew)`.

## Risks
Hebrew text has directionality and shaping considerations outside this byte conversion layer; this module only maps code points. Unicode Hebrew presentation forms are not represented unless explicitly present in the table, and most will fail reverse conversion. Case mapping is not Unicode-aware beyond the byte tables. `char2uni()` assumes a valid one-byte input buffer and rejects NUL through the zero sentinel.

## Test/Build Signals
Build signals include the large Hebrew reverse page coverage and `cp862` module metadata. Runtime tests should validate Hebrew letter round trips, ASCII behavior, representative symbol and box-drawing mappings, no-op behavior for Hebrew case maps where applicable, `-EINVAL` for unsupported presentation forms, `-ENAMETOOLONG` for no output space, and registration as `cp862`.
