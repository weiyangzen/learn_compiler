# Research: sources/linux/drivers/md/dm-bufio.c

## Purpose
`dm-bufio.c` implements Device Mapper's block-buffer cache abstraction. It lets metadata-heavy targets cache fixed-size blocks from a block device, read or create buffers, mark ranges dirty, asynchronously write back dirty buffers, forget clean buffers, and participate in kernel memory reclaim through per-client shrinkers plus a global cleanup worker.

## Important APIs and Data Structures
The public API is exported through functions such as `dm_bufio_client_create`, `dm_bufio_client_destroy`, `dm_bufio_read`, `dm_bufio_get`, `dm_bufio_new`, `dm_bufio_prefetch`, `dm_bufio_release`, `dm_bufio_mark_partial_buffer_dirty`, `dm_bufio_write_dirty_buffers`, `dm_bufio_issue_flush`, `dm_bufio_issue_discard`, `dm_bufio_forget`, and accessors for block data, block number, client, block size, device size, and the underlying `dm_io_client`.

Core state is split between `struct dm_bufio_client`, `struct dm_buffer`, and `struct dm_buffer_cache`. A client owns the block device, block size, dm-io client, reserved buffers, callbacks, shrinker, wait queue, and cache. Each buffer stores its block number, data allocation mode, holder count, last access time, state bits, dirty/write ranges, clean-vs-dirty list mode, and optional debug stack trace. The cache shards buffers across rbtrees protected by either rwsems or bottom-half spinlocks for `DM_BUFIO_CLIENT_NO_SLEEP`, while clean and dirty buffers are ordered by a clock-style LRU.

## Control Flow
Client creation validates sector-aligned block size, initializes sharded cache trees, creates dm-io and slab caches, allocates reserved buffers, registers a shrinker, and links the client into the global client list. Reads and creates funnel through `new_read`: first it tries `cache_get`, then under the client lock allocates or reuses a buffer via `__bufio_new`, inserts it with `B_READING` set when a disk read is needed, submits dm-io, waits where allowed, and returns the data pointer with a held buffer.

Dirtying a buffer records the dirty byte range and moves it to the dirty LRU. Writeback walks dirty buffers, sets write ranges, submits writes, moves completed buffers back to clean state, records asynchronous errors, and issues a flush for synchronous writeback. Eviction uses LRU predicates that skip held buffers and may avoid waiting in no-sleep mode. Memory pressure enters through `dm_bufio_shrink_scan`, queues per-client shrink work, and global cleanup checks dirty watermarks before evicting old clean buffers across clients.

## Dependencies
This file depends on Linux block, bio, shrinker, rbtree, slab, vmalloc, workqueue, jiffies, and stacktrace facilities. Device Mapper dependencies include `<linux/dm-bufio.h>`, `<linux/dm-io.h>`, `<linux/device-mapper.h>`, and local `dm.h` helpers such as hash-lock sizing and logging.

## Integration Points
Device Mapper persistent-data code uses bufio clients as the block cache beneath metadata block managers. The exported symbols make the cache available to other dm targets. Integration also occurs with memory reclaim through kernel shrinkers, with dm-io for actual block I/O, with global module init/exit for workqueue lifetime, and with sysfs/module parameters for cache sizing and retention behavior.

## Risks
The highest-risk areas are concurrent buffer lifetime, state-bit transitions around `B_READING`, `B_WRITING`, and `B_DIRTY`, and interactions between client locks and sharded cache-tree locks. Writeback error propagation is asynchronous, so callers must flush and inspect errors at the right time. No-sleep mode changes locking primitives and eviction choices. Leaked held buffers prevent destruction cleanup and are only warned about. Partial dirty ranges must remain valid and merged correctly.

## Test and Build Signals
Build signals include successful compilation with dm-io, shrinker, static key, and optional `CONFIG_DM_DEBUG_BLOCK_STACK_TRACING` configurations. Runtime test signals should cover cached read hits, read misses, `dm_bufio_new` without disk read, prefetch, dirty partial writes, synchronous writeback plus flush, discard issuance, forget/forget-range behavior, shrinker reclamation, client destroy with no held buffers, and no-sleep clients under request-context constraints.
