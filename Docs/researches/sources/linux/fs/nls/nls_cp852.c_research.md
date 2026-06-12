# Research: sources/linux/fs/nls/nls_cp852.c

## Purpose
This file implements the Linux NLS module for code page 852, a Central and Eastern European DOS charset. It converts between CP852 bytes and Unicode code points and provides byte-level case maps for filesystem filename comparison and normalization.

## Important APIs/Data Structures
- `charset2uni[256]` is the forward map from CP852 bytes to Unicode, including ASCII and Central/Eastern European Latin letters.
- Reverse lookup pages `page00`, `page01`, `page02`, and `page25` provide exact Unicode-to-CP852 mappings for Latin, extended Latin, combining/spacing modifier coverage used by the table, and box-drawing characters.
- `page_uni2charset[256]` selects a reverse page by Unicode high byte, with unsupported pages set to `NULL`.
- `charset2lower[256]` and `charset2upper[256]` encode CP852-specific ASCII and extended-letter case pairs.
- The registered `struct nls_table` exposes charset `"cp852"` with `uni2char()` and `char2uni()` callbacks.

## Control Flow
The module load path calls `register_nls(&table)` in `init_nls_cp852()`. Unicode-to-byte conversion validates output space, splits the Unicode code point into high and low bytes, chooses the reverse page, and emits the mapped CP852 byte only if the lookup slot is nonzero. Failed lookups return `-EINVAL`.

Byte-to-Unicode conversion is a direct array lookup in `charset2uni`. A result of `0x0000` is treated as invalid; otherwise one byte is consumed. `exit_nls_cp852()` removes the table from the NLS registry.

## Dependencies
The file depends on Linux module infrastructure, `<linux/nls.h>` for the NLS table contract, and errno constants. Its generated data comes from Unicode charset tables and intentionally omits non-exact reverse mappings.

## Integration Points
Filesystems that request `cp852` through the NLS layer use these callbacks for legacy Central/Eastern European filenames. The case maps are integration data for lookup behavior where the filesystem performs case-insensitive matching. Module metadata identifies the table as `NLS Codepage 852 (Central/Eastern Europe)`.

## Risks
The CP852 repertoire contains many diacritic-sensitive letters; replacing exact mappings with approximations would be incorrect and is not supported by this file. The reverse-page array can only find Unicode pages explicitly listed in the file. `char2uni()` does not validate `boundlen`, and the zero sentinel makes Unicode NUL invalid in both directions. Incorrect case table entries would affect filename equality.

## Test/Build Signals
Build checks should verify the `cp852` module compiles and exports valid init/exit metadata. Runtime checks should include representative Polish/Czech/Hungarian style letters from the extended range, ASCII passthrough, box-drawing round trips, case-pair folding, `-EINVAL` for unsupported Unicode, and `-ENAMETOOLONG` for zero output length.
