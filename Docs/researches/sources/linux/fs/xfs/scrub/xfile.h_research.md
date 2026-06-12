# Research: sources/linux/fs/xfs/scrub/xfile.h

## Purpose
`xfile.h` declares the scrub temporary-file abstraction used by online checking and repair code to stage large memory-like datasets in a reclaimable shmem-backed file.

## Important APIs/Data Structures
- `struct xfile` contains only `struct file *file`, keeping ownership and lifecycle explicit.
- Constructor/destructor: `xfile_create` and `xfile_destroy`.
- Byte-copy operations: `xfile_load`, `xfile_store`, `xfile_discard`, and `xfile_seek_data`.
- Folio access: `xfile_get_folio`, `xfile_put_folio`, `XFILE_ALLOC`, and `XFILE_MAX_FOLIO_SIZE`.
- `xfile_bytes` reports backing allocation in bytes from the inode's `i_blocks`.

## Control Flow
The header does not implement major control flow beyond `xfile_bytes`; it exposes a lifecycle where callers create an xfile, use copy or locked-folio APIs to store temporary scrub state, optionally discard ranges, and destroy the xfile when done.

## Dependencies
The declarations rely on Linux `struct file`, `struct folio`, `loff_t`, page-cache sizing macros, and XFS scrub code including `xfile.c`. The `xfile_bytes` helper depends on inode block accounting and `SECTOR_SHIFT`.

## Integration Points
Consumers in scrub and repair code include this header when they need temporary indexed storage. The folio API is intended for higher-level array-like structures such as scrub staging containers that can operate directly on page-cache folios.

## Risks
The wrapper is intentionally minimal, so misuse is easy: callers must not expose the underlying file to userspace, must coordinate concurrent access, and must not request objects spanning folio boundaries through `xfile_get_folio`.

## Test/Build Signals
Header build coverage comes from compiling scrub helpers with `CONFIG_XFS_ONLINE_SCRUB` and tmpfs support. Tests should verify byte accounting after writes and discards and compile-check callers using both byte-copy and folio paths.
