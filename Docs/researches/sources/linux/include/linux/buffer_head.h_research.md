# Research: sources/linux/include/linux/buffer_head.h

## Purpose
Defines the legacy buffer-head interface used to map filesystem blocks to folio/page regions, track buffer state, and bridge older block I/O paths with bio-backed infrastructure.

## Important APIs/Data Structures
`enum bh_state_bits` defines state flags. `struct buffer_head` stores state, page/folio linkage, block number, size, data pointer, block device, completion callback, metadata association, refcount, and locks. APIs cover dirtying, locking, reading, writing, mapping, block write helpers, metadata buffer lists, migration, and buffer LRU handling.

## Control Flow
Inline helpers set/test state bits, manage references, read or readahead buffers, map buffers to superblocks, and lock/wait on buffers. External functions perform I/O, writeback, allocation, and address-space operations.

## Dependencies
Includes core type, block, filesystem, pagemap, wait, and atomic headers.

## Integration Points
Used by buffer-head-backed filesystems, block device alias cleanup, writeback, folio invalidation, page fault write paths, and metadata sync.

## Risks
Memory ordering around `BH_Uptodate` is explicit and must be preserved. Refcount, lock, and dirty-state misuse can cause data loss, stale reads, leaks, or deadlocks.

## Test/Build Signals
Config `CONFIG_BUFFER_HEAD` controls real versus stub helpers. Tests should cover read/write paths, dirty/writeback state, folio invalidation, migration, sync, and blocksize/page-boundary cases.
