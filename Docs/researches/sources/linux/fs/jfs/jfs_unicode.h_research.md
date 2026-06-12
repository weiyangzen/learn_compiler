# Research: sources/linux/fs/jfs/jfs_unicode.h

## Purpose

`jfs_unicode.h` declares JFS Unicode conversion APIs and provides inline helpers for copying, comparing, endian-converting, and uppercasing JFS Unicode strings. It is used by directory/name handling code that stores names as little-endian 16-bit values on disk.

## Important APIs/Data Structures

- Public functions: `get_UCSname()` and `jfs_strfromUCS_le()`.
- Cleanup macro: `free_UCSname(COMP)` frees an allocated `component_name.name`.
- String helpers: `UniStrcpy()`, `UniStrncpy_le()`, `UniStrncmp_le()`, `UniStrncpy_to_le()`, and `UniStrncpy_from_le()`.
- Case helpers: `UniToupper()` and `UniStrupr()` use `NlsUniUpperTable` and `NlsUniUpperRange`.
- Depends on `struct component_name` from `jfs_types.h` and Linux/JFS NLS UCS-2 data.

## Control Flow

The inline copy helpers iterate until either a source NUL or requested length and pad remaining destination space with zeroes where appropriate. The little-endian helpers convert through `cpu_to_le16()` or `__le16_to_cpu()` at the boundary. `UniStrncmp_le()` compares native `wchar_t` input to little-endian UCS-2 input for a bounded length. `UniToupper()` first uses the direct Latin uppercase table, then scans range tables for non-Latin characters; `UniStrupr()` applies it in place.

## Dependencies

The header includes Linux slab allocation for `free_UCSname()`, byteorder helpers, JFS base types, and `../nls/nls_ucs2_data.h` uppercase tables. It references `struct dentry` and `struct nls_table` through function declarations.

## Integration Points

- `jfs_unicode.c` implements declared conversion functions.
- Directory lookup, create, and comparison code use the inline string and case helpers for case-sensitive or case-folded name processing.
- `component_name` buffers produced by `get_UCSname()` are cleaned with `free_UCSname()`.

## Risks

- The helpers perform simple bounded loops and assume destination buffers are large enough for the requested length.
- Uppercase conversion depends on static NLS UCS-2 tables; unsupported characters are returned unchanged.
- Mixing native `wchar_t` and little-endian `__le16` names can lead to endian bugs if helper choice is wrong.

## Test/Build Signals

- Build coverage should include directory/name code that uses both little-endian and native helpers.
- Tests should verify copy padding, bounded compare results, endian conversion, and uppercase behavior for Latin and range-table characters.
- Sparse/endian checks are useful because the header intentionally crosses native and little-endian string forms.
