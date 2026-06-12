# Research: sources/linux/fs/ntfs/bdev-io.c

## Purpose
`bdev-io.c` provides low-level NTFS block-device I/O helpers. It supports direct synchronous metadata reads from a block device and page-cache-backed writes into the block device mapping.

## Important APIs/data structures
- `ntfs_bdev_read(struct block_device *bdev, char *data, loff_t start, size_t size)` reads bytes from a sector-aligned device offset, using `bdev_rw_virt` for non-vmalloc buffers and chained BIOs for vmalloc buffers.
- `ntfs_bdev_write(struct super_block *sb, void *buf, loff_t start, size_t size)` writes bytes through `sb->s_bdev->bd_mapping` folios.
- Uses `struct bio`, `struct block_device`, `struct super_block`, `struct folio`, sector offsets, and page-cache index arithmetic.

## Control flow
- Read rejects non-sector-aligned `start`. For linear memory it delegates to `bdev_rw_virt`; for vmalloc memory it allocates a BIO sized by `bio_max_segs`, adds vmalloc chunks, chains additional BIOs when needed, submits the previous BIO, waits on the final BIO, and releases it.
- Write computes the page-cache folio range covering `[start, start + size)`, reads each block-device folio, copies the matching buffer slice into the folio, marks it uptodate and dirty, and drops the folio reference.

## Dependencies
- Includes `<linux/blkdev.h>` and `ntfs.h`.
- Depends on Linux BIO helpers (`bio_alloc`, `bio_add_vmalloc_chunk`, `bio_chain`, `submit_bio`, `submit_bio_wait`, `bio_put`), vmalloc address detection, block-device virtual I/O, folio mapping helpers, and NTFS error logging.

## Integration points
- Intended for NTFS metadata paths that need raw block-device access outside normal file attributes.
- `ntfs_bdev_write` integrates with the block device address_space rather than issuing direct writes, so writeback later flushes dirty folios.

## Risks
- The read path sets `op = REQ_OP_READ | REQ_META | REQ_SYNC` but later compares `op == REQ_OP_READ`, so the vmap invalidation branch is unreachable with the current bitwise flags.
- `bio_alloc` results are not checked for NULL in this file.
- Chained BIO lifecycle is subtle: intermediate BIOs are submitted after chaining, while only the final BIO is waited on and put directly.
- The write helper does not explicitly flush or wait for dirty block-device folios; callers must understand that persistence is asynchronous.

## Test/build signals
- Build depends on the target kernel BIO API shape, especially `bio_alloc` and vmalloc chunk helpers.
- Tests should include sector-alignment rejection, vmalloc and non-vmalloc reads, multi-page/multi-BIO reads, partial-page writes, and I/O error propagation from `read_mapping_folio` or `submit_bio_wait`.
