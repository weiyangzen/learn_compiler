# Research: sources/linux/fs/squashfs/file_cache.c

## Purpose
Provides the cached file-block read implementation selected by `CONFIG_SQUASHFS_FILE_CACHE`. It decompresses a file data block into the SquashFS data cache and then copies it into page-cache folios.

## Important APIs/Data Structures
- `squashfs_readpage_block()` is the configuration-specific function declared in `squashfs.h` and called by `file.c`.
- Uses `squashfs_get_datablock()` to populate `msblk->read_page` cache entries.
- Uses `squashfs_copy_cache()` from `file.c` to fill page-cache folios.

## Control Flow
The function requests the compressed data block from the data cache, checks `buffer->error`, copies expected bytes into the relevant folios when successful, releases the cache entry, and returns the cache error code.

## Dependencies
Depends on the generic cache implementation and file copy helper. The size and existence of `msblk->read_page` depend on `super.c` and `SQUASHFS_READ_PAGES`.

## Integration Points
Linked instead of `file_direct.c` when Kconfig selects file-cache mode. It shares the `squashfs_readpage_block()` symbol consumed by `file.c`.

## Risks
This mode uses extra memory for decompressed data but simplifies direct page-cache error handling. A zero-sized read-page cache would make this path unsuitable, but Kconfig and `SQUASHFS_READ_PAGES` tie it to file-cache mode.

## Test/Build Signals
A build with `CONFIG_SQUASHFS_FILE_CACHE` must link this file and not `file_direct.c`. Runtime reads should populate multiple pages from one decompressed block and release cache entries correctly.
