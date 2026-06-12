# Research: sources/linux/fs/nls/nls_cp855.c

## Purpose
This file provides the Linux NLS implementation for code page 855, a Cyrillic DOS charset. It enables filesystem code to translate CP855 bytes to Unicode, translate exact Unicode Cyrillic and symbol code points back to CP855, and perform CP855-specific byte case folding.

## Important APIs/Data Structures
- `charset2uni[256]` maps bytes to Unicode, with ASCII plus Cyrillic letters and selected symbols in the high-byte range.
- Reverse lookup pages `page00`, `page04`, `page21`, and `page25` cover ASCII/Latin-1, Cyrillic, number-like/symbol entries, and box/block drawing.
- `page_uni2charset[256]` maps Unicode high pages to those reverse arrays.
- `charset2lower[256]` and `charset2upper[256]` encode byte case relationships for ASCII and CP855 Cyrillic letters.
- The `struct nls_table table` registers charset `"cp855"` and points to `uni2char()` and `char2uni()`.

## Control Flow
`init_nls_cp855()` registers the table when the module starts. `uni2char()` requires a positive `boundlen`, selects a reverse page from the Unicode high byte, and returns one output byte when the selected low-byte slot is nonzero. If there is no output space, it returns `-ENAMETOOLONG`; if the code point is not exactly representable, it returns `-EINVAL`.

`char2uni()` converts the first raw byte through `charset2uni`, rejects a zero result, and otherwise returns one consumed byte. Module exit unregisters the table.

## Dependencies
The module uses the Linux NLS API, module initialization/exit macros, and errno definitions. The generated comment documents that the reverse mapping contains exact mappings only.

## Integration Points
The NLS registry entry named `cp855` is used by filesystems mounting media encoded with this Cyrillic codepage. Filename conversion, case-insensitive lookup, and module lifecycle all route through the registered `nls_table`. Metadata describes it as `NLS Codepage 855 (Cyrillic)`.

## Risks
CP855 Cyrillic byte order differs from other Cyrillic codepages such as CP866, so substituting tables would produce readable ASCII but wrong Cyrillic filenames. Not all Unicode Cyrillic characters have CP855 bytes. The reverse lookup's zero sentinel rejects Unicode NUL and unmapped entries. Case mapping is limited to the codepage table, not full Unicode casing.

## Test/Build Signals
Build signals are the static table definitions, `cp855` table initializer, and module metadata. Runtime tests should load `cp855`, check representative Cyrillic upper/lower pairs, validate ASCII identity, exercise box-drawing mappings, verify failure for unsupported Unicode and no output space, and confirm unregister on module unload.
