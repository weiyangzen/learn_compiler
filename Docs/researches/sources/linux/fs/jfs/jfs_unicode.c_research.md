# Research: sources/linux/fs/jfs/jfs_unicode.c

## Purpose

`jfs_unicode.c` converts between JFS Unicode names and VFS byte strings. It supports little-endian UCS-2 to charset conversion for directory lookup/readdir output and allocation/conversion of incoming dentry names to JFS `component_name` buffers.

## Important APIs/Data Structures

- `jfs_strfromUCS_le()` converts a little-endian 16-bit JFS name to a NUL-terminated byte string using an optional `struct nls_table`.
- Static `jfs_strtoUCS()` converts a VFS byte string to a native `wchar_t` buffer using optional NLS `char2uni()`.
- `get_UCSname()` validates name length, allocates a `component_name.name` buffer, and fills `component_name.namlen`.
- The file uses `struct component_name` from `jfs_types.h`, `struct dentry`, and `JFS_SBI(dentry->d_sb)->nls_tab`.

## Control Flow

`jfs_strfromUCS_le()` iterates until `len` or a zero UCS character. With a configured codepage, each UCS value is passed to `uni2char()` and unconvertible characters become `?`. Without a codepage, it accepts Latin-1 byte values directly and replaces non-Latin-1 values with `?`, printing a limited warning that suggests mounting with UTF-8.

`jfs_strtoUCS()` converts input bytes to `wchar_t` with `char2uni()` when an NLS table is present. Conversion errors are logged and returned as negative/short conversion codes. Without a codepage, bytes are widened directly. Both paths append a zero terminator.

`get_UCSname()` rejects names longer than `JFS_NAME_MAX`, allocates `(length + 1) * sizeof(wchar_t)` with `GFP_NOFS`, calls `jfs_strtoUCS()`, and frees the buffer on conversion failure.

## Dependencies

The file depends on Linux filesystem dentries, slab allocation, NLS tables, and JFS incore superblock state. It includes JFS filesystem limits, Unicode helpers, and debug logging.

## Integration Points

- Directory and lookup/create paths use `get_UCSname()` to transform VFS dentries into JFS internal names.
- Directory listing and lookup comparison code use `jfs_strfromUCS_le()` to present on-disk little-endian names to VFS users.
- `jfs_unicode.h` declares the public functions and `free_UCSname()` cleanup helper.

## Risks

- Output buffer sizing is the caller's responsibility for `jfs_strfromUCS_le()`; multibyte NLS output can require up to `NLS_MAX_CHARSET_SIZE` per UCS character.
- Without an NLS table, non-Latin-1 characters are lossy and only warned a limited number of times.
- `jfs_strtoUCS()` returns conversion errors directly; callers must treat negative values as failure and free allocated buffers.
- `wchar_t` storage is used internally, while on-disk names are little-endian 16-bit values; conversion boundaries must remain explicit.

## Test/Build Signals

- Tests should cover ASCII, Latin-1, multibyte NLS, invalid byte sequences, overlong names, and NUL-terminated shorter-than-length names.
- Mount option tests with and without an `iocharset` table should verify lossy fallback behavior.
- Memory-failure injection should verify `get_UCSname()` returns `-ENOMEM` and no leak occurs.
