# Research: sources/linux/fs/squashfs/cache.c

## Purpose
Provides the generic SquashFS decompressed-block cache used for metadata, fragments, and optionally file data in the cached read mode. It avoids repeated decompression for packed metadata and fragment blocks.

## Important APIs/Data Structures
- `struct squashfs_cache` and `struct squashfs_cache_entry` are defined in `squashfs_fs_sb.h` and managed here.
- `squashfs_cache_init()`, `squashfs_cache_delete()`, `squashfs_cache_get()`, and `squashfs_cache_put()` implement lifecycle and reference-counting.
- `squashfs_read_metadata()` reads arbitrary metadata spans across compressed metadata blocks.
- `squashfs_get_fragment()`, `squashfs_get_datablock()`, and `squashfs_read_table()` are higher-level helpers.

## Control Flow
`squashfs_cache_get()` searches the round-robin cache under a spinlock. On miss, it waits for an unused entry, marks it pending, reads/decompresses using `squashfs_read_data()`, then wakes waiters. On hit, it increments the refcount and waits if another thread is filling the entry. `squashfs_read_metadata()` loops over metadata cache entries, copies requested bytes, and advances block/offset pairs.

## Dependencies
Depends on wait queues, spinlocks, memory allocation, `squashfs_read_data()`, and `page_actor` for the buffers that receive decompressed data. It relies on `msblk->block_cache`, `fragment_cache`, and `read_page` initialized by `super.c`.

## Integration Points
Almost every SquashFS parser uses `squashfs_read_metadata()`: inode, directory, lookup, id, fragment, xattr, and export code. `squashfs_read_table()` is used at mount time for superblock and index tables.

## Risks
Cache correctness depends on balanced `squashfs_cache_put()` calls and pending/waiter state. Corrupt metadata offsets or short entries propagate `-EIO`. Allocation failure during mount prevents filesystem setup. The cache is not for normal file page-cache data except through `file_cache.c`'s configured read-page cache.

## Test/Build Signals
Runtime signals include successful mount table reads, directory traversal, xattr reads, and fragment-backed file reads. Stress with parallel metadata reads should not deadlock on `wait_queue` or leave entries permanently pending.
