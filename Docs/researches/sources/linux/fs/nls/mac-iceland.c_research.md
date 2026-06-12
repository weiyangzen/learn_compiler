# Research: sources/linux/fs/nls/mac-iceland.c

## Purpose

`mac-iceland.c` implements the Linux NLS translation table for the classic Macintosh Icelandic code page. Its role is to convert filesystem names between single-byte `maciceland` storage and Unicode `wchar_t` values, then publish that behavior as a kernel NLS module.

## Important APIs/Data Structures

The main forward table is `charset2uni[256]`. Reverse Unicode-to-byte mappings are split across `page00`, `page01`, `page02`, `page03`, `page20`, `page21`, `page22`, `page25`, and `pagef8`, with `page_uni2charset[256]` selecting a page by Unicode high byte. `charset2lower[256]` and `charset2upper[256]` implement code-page-native case conversion. A static `struct nls_table table` exports the charset name `maciceland` and hooks for `uni2char()` and `char2uni()`.

## Control Flow

Module load runs `init_nls_maciceland()`, which registers the table with the NLS core. Module unload runs `exit_nls_maciceland()`, which unregisters it. For Unicode-to-byte conversion, `uni2char()` rejects zero-length output buffers, indexes the proper reverse page, writes one byte when a mapping exists, and reports `-EINVAL` otherwise. For byte-to-Unicode conversion, `char2uni()` indexes `charset2uni[*rawstring]`, rejects `0x0000`, and returns `1` for a single consumed byte.

## Dependencies

The file includes Linux module, kernel, string, NLS, and errno headers. It depends on the NLS registry provided by `nls_base.c`, specifically `register_nls()` and `unregister_nls()`. It also depends on generated Unicode mapping data for Icelandic Macintosh byte assignments, including Latin, modifier, punctuation, symbol, box/graphics, and private-use pages.

## Integration Points

The registered `struct nls_table` is consumed by filesystem charset loading paths when a mount or filesystem option requests `maciceland`. The case arrays feed filesystem comparisons that rely on NLS case folding. Module metadata identifies the artifact as `NLS Codepage maciceland` and declares a dual BSD/GPL license.

## Risks

Because reverse lookups use a zero byte to mean unmapped, valid mapping data must not depend on returning byte `0x00` through the generic table path. The generated table must remain internally consistent with `charset2uni` or filenames can fail to round trip. Icelandic-specific case pairs and extended characters are especially sensitive because incorrect `charset2lower` or `charset2upper` values can change lookup semantics on case-insensitive filesystems.

## Test/Build Signals

Compilation should verify all static table initializers and NLS module hooks. Runtime checks should confirm registration under `maciceland`, successful conversion of representative ASCII and Icelandic accented characters, expected failures for unmapped Unicode points, and stable lower/upper folding for the code page's alphabetic bytes. Round-trip tests should include characters from the reverse pages listed above.
