# Research: sources/linux/fs/nls/nls_utf8.c

## Purpose
This file registers UTF-8 as an NLS charset so filesystem code can use the common `struct nls_table` conversion interface for UTF-8 names.

## Important APIs/Data Structures
It defines `identity[256]` for byte-preserving upper/lower maps, `uni2char`, `char2uni`, and an `nls_table` with `.charset = "utf8"`. Conversion delegates to `utf32_to_utf8` and `utf8_to_utf32`.

## Control Flow
`init_nls_utf8` fills the identity table and registers the NLS table. `uni2char` checks output space, converts one Unicode scalar to UTF-8, and writes `?` plus returns `-EINVAL` on conversion failure. `char2uni` decodes one UTF-8 sequence, rejects errors or values above `MAX_WCHAR_T`, and substitutes `?` on failure. Exit unregisters the table.

## Dependencies
The file depends on `linux/nls.h` for UTF conversion helpers and `MAX_WCHAR_T`, module infrastructure, errno values, and kernel string/kernel headers.

## Integration Points
Consumers load it with `load_nls("utf8")`. The identity case maps intentionally avoid charset-level case conversion, leaving UTF-8 bytes unchanged for upper/lower operations.

## Risks
The module name is `utf8`, not necessarily aliases such as `utf-8`. Case conversion is identity, so case-insensitive filesystems need separate Unicode-aware folding if required. Invalid sequences are reported with substitution in `*uni` or output byte, which callers must handle carefully.

## Test/Build Signals
Tests should cover ASCII, multi-byte UTF-8, insufficient output buffer, invalid UTF-8 input, code points exceeding `MAX_WCHAR_T`, identity case maps, and successful register/unregister.
