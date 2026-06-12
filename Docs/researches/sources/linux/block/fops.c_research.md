# Research: sources/linux/block/fops.c

## Purpose
This file implements the block device file operations exposed through `def_blk_fops`. It is the VFS-facing read, write, seek, mmap, fsync, fallocate, and io_uring command layer for raw block device files, bridging inode-backed file operations to BIO submission and page-cache helpers.

## Important APIs/Data Structures
- `def_blk_fops` wires block devices into the VFS through `open`, `read_iter`, `write_iter`, `fsync`, `fallocate`, `unlocked_ioctl`, and `uring_cmd`.
- `struct blkdev_dio` carries direct-I/O completion state, including synchronous waiter tracking, async `kiocb` completion, accumulated size, and the embedded first BIO.
- `blkdev_direct_IO()`, `__blkdev_direct_IO()`, `__blkdev_direct_IO_simple()`, and `__blkdev_direct_IO_async()` implement aligned direct I/O with optional metadata integrity, polling, and atomic-write flags.
- `def_blk_aops` exposes the mapping behavior for block device inodes, selecting either buffer-head or iomap-backed address-space operations depending on configuration.
- `file_to_blk_mode()` translates file flags into `BLK_OPEN_*` bits used by lower block open and permission code.

## Control Flow
- `blkdev_open()` derives the block open mode, optionally uses the file as the exclusive holder token, checks `bdev_permission()`, fetches the `struct block_device`, and delegates to `bdev_open()`.
- Read and write operations first clamp requests to device capacity. Direct I/O paths validate logical-block alignment and submit BIOs; buffered paths run through iomap or buffer-head address-space helpers while holding the inode lock against block-size changes.
- Direct-write fallback allows partial direct completion followed by buffered completion through `direct_write_fallback()`.
- `blkdev_fsync()` flushes dirty page-cache state and then issues a device cache flush with `blkdev_issue_flush()`.
- `blkdev_fallocate()` validates mode, alignment, and bounds, invalidates overlapping cache state, and issues zeroout or punch-hole style operations against the device.
- `blkdev_uring_cmd()` currently supports discard through an async BIO chain and task-work completion callback.

## Dependencies
- Includes core block types from `<linux/blkdev.h>`, integrity helpers from `<linux/blk-integrity.h>`, and buffered/IOMAP helpers from `<linux/buffer_head.h>`, `<linux/mpage.h>`, and `<linux/iomap.h>`.
- Depends on lower-level block helpers from local `blk.h`, plus generic VFS and MM infrastructure such as `filemap_read()`, `iomap_file_buffered_write()`, and `kiocb` helpers.

## Integration Points
- Pairs with `ioctl.c` through `def_blk_fops.unlocked_ioctl` and `uring_cmd`.
- Relies on `bdev.c` and `genhd.c` infrastructure for `bdev_open()`, permissions, disk capacity, integrity capability, and atomic-write capability.
- Exposes block-device mappings to filesystems and userspace tools that operate on raw `/dev/*` nodes.

## Risks
- Direct-I/O completion is split across sync, async, and polled cases; refcount or completion mistakes would surface as use-after-free or double-complete bugs.
- Buffered I/O explicitly synchronizes with block-size changes; regressions here risk stale folio geometry and page-cache corruption.
- The direct-I/O path mixes integrity metadata, NOWAIT semantics, and atomic-write flags, which increases corner-case surface.

## Test/Build Signals
- Build signals depend on `CONFIG_BUFFER_HEAD`, iomap APIs, and io_uring command support matching the signatures used here.
- High-value runtime tests are aligned and misaligned raw reads/writes, direct-plus-buffered fallback, read-only device enforcement, `fallocate()` zeroing, metadata-integrity writes, and io_uring discard behavior.
