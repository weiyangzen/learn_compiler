# Research: sources/linux/fs/nls/nls_cp874.c

## Purpose
This file implements the Linux NLS table for code page 874, described as the Thai charset CP874/TIS-620. It converts CP874 bytes to Unicode, converts exact Unicode Thai and symbol code points back to CP874, and provides byte case maps for the NLS interface.

## Important APIs/Data Structures
- `charset2uni[256]` maps bytes to Unicode, including ASCII, Thai code points, and selected punctuation/symbol values.
- Reverse lookup pages `page00`, `page0e`, and `page20` cover Latin/control, Thai Unicode page `0x0e`, and selected general punctuation.
- `page_uni2charset[256]` maps Unicode high-byte pages to those reverse tables.
- `charset2lower[256]` and `charset2upper[256]` mostly preserve bytes except ASCII case conversion, because Thai letters do not have upper/lowercase pairs.
- `table` registers charset `"cp874"` and includes `.alias = "tis-620"`.
- `MODULE_ALIAS_NLS(tis-620)` exposes the alternate NLS module alias.

## Control Flow
`init_nls_cp874()` registers the table on module load. `uni2char()` validates output capacity, selects the reverse page from the Unicode high byte, and emits one byte when an exact mapping exists. Unsupported Unicode values return `-EINVAL`, while no output room returns `-ENAMETOOLONG`.

`char2uni()` maps one raw byte through `charset2uni`, rejects zero, and returns one consumed byte. `exit_nls_cp874()` unregisters the table on module removal.

## Dependencies
The implementation depends on kernel module support, Linux NLS definitions and registration functions, and errno values. The generated table comment documents exact reverse mappings from Unicode charset data.

## Integration Points
The module integrates through the NLS registry as charset `cp874` with alias `tis-620`, allowing filesystems or module autoload paths to request either name. It is used for Thai legacy filename conversion and case-table access through `struct nls_table`.

## Risks
Thai text has ordering and combining-mark concerns outside this byte mapping layer; this file only maps individual code points. CP874 and TIS-620 are exposed together here, but any bytes or symbols outside the table fail reverse conversion. The zero sentinel rejects Unicode NUL. Case folding is not meaningful for Thai beyond ASCII entries, so callers must not infer Unicode linguistic casing.

## Test/Build Signals
Build signals include the `cp874` table, `.alias = "tis-620"`, `MODULE_DESCRIPTION("NLS Thai charset (CP874, TIS-620)")`, and `MODULE_ALIAS_NLS(tis-620)`. Runtime tests should verify Thai byte round trips, ASCII behavior, alias lookup through `tis-620`, selected punctuation mappings, unsupported Unicode returning `-EINVAL`, and `uni2char()` returning `-ENAMETOOLONG` for no output space.
