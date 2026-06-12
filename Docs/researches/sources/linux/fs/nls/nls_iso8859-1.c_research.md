# Research: sources/linux/fs/nls/nls_iso8859-1.c

## Purpose
This file implements the ISO 8859-1 NLS module for Latin-1 Western European text. It provides single-byte conversion between charset bytes and Unicode code points and supplies per-byte upper/lower case maps.

## Important APIs/Data Structures
The central data structures are `charset2uni[256]`, `page00[256]`, `page_uni2charset[256]`, `charset2lower[256]`, `charset2upper[256]`, and the registered `nls_table` with `.charset = "iso8859-1"`. `uni2char` and `char2uni` are the conversion callbacks.

## Control Flow
`uni2char` checks `boundlen`, derives the high and low bytes of the Unicode value, looks up the reverse page from `page_uni2charset`, and emits one charset byte when a mapping exists. `char2uni` indexes `charset2uni` by the input byte and rejects entries that map to zero. Init registers the table; exit unregisters it.

## Dependencies
The file depends on the kernel module framework, `linux/nls.h`, `linux/errno.h`, and the NLS registry functions `register_nls` and `unregister_nls`.

## Integration Points
The NLS registry exposes this table to filesystems and filename conversion code that request `iso8859-1`. Case-insensitive filesystem logic can use the exported `charset2lower` and `charset2upper` arrays through the table.

## Risks
The generic `char2uni` zero check means byte 0 is treated as invalid by this table callback, matching the generated NLS pattern but important for callers that separately handle string termination. Reverse mappings only cover page 0, so any Unicode value outside Latin-1 returns `-EINVAL`. Table corruption would directly affect all conversions because there is no algorithmic fallback.

## Test/Build Signals
Build signals are successful module compilation and `register_nls(&table)` during init. Conversion tests should cover printable ASCII, high Latin-1 bytes, unmappable Unicode outside page 0, output `boundlen <= 0`, and upper/lower maps for ASCII and accented Latin letters.
