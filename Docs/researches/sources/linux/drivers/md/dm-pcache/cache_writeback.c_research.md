# Research: sources/linux/drivers/md/dm-pcache/cache_writeback.c

## Purpose
`cache_writeback.c` implements asynchronous writeback for dirty dm-pcache entries. It walks ksets from the dirty tail, decodes dirty keys into a temporary tree, submits writes to the backing device, and advances the persisted dirty tail only after all submitted writes complete successfully and the backing device is flushed.

## Important APIs/Data Structures
- `cache_writeback_init()` initializes `cache->writeback_key_tree`, resets `writeback_ctx.pending`, and queues writeback work.
- `cache_writeback_exit()` cancels the delayed worker, flushes the backing device, and destroys the temporary tree.
- `cache_writeback_fn()` is the delayed-work entry point that reads the current dirty tail, decides whether work exists, and schedules the next pass.
- `struct pcache_cache_writeback_ctx` fields used here include `pending`, `ret`, and `advance`.
- `cache_key_writeback()` converts a cache key into one or more coalesced `pcache_backing_dev_req` writes.
- `cache_kset_insert_tree()` decodes on-media kset keys into `writeback_key_tree`.

## Control Flow
The worker serializes with `cache->writeback_lock` and skips work if a previous batch is pending or the target is stopping. It snapshots `cache->dirty_tail`, copies the on-media kset into `wb_kset_onmedia_buf`, and treats bad magic, bad CRC, or memory-copy failure as a clean/no-work state. A kset marked `PCACHE_KSET_FLAGS_LAST` moves the dirty tail to the next cache segment and requeues immediately.

For a normal kset, decoded keys are inserted into the writeback tree. `cache_wb_tree_writeback()` seeds the pending count with one reference, submits writes for every dirty key, deletes tree keys, then drops the seed reference. Each backing-device completion calls `writeback_ctx_end()`. The last completion flushes the backing device, advances `cache->dirty_tail` by the kset size, persists the dirty-tail encoding, and queues another immediate writeback pass.

## Dependencies
The implementation depends on cache tree/key helpers from `cache.h`, backing request helpers from `backing_dev.h`, cache device addressing from `cache_dev.h`, and target state/logging from `dm_pcache.h`. It relies on `copy_mc_to_kernel()` for persistent-memory reads and on backing-device request coalescing to split non-contiguous persistent ranges.

## Integration Points
The cache start path initializes this worker, and cache stop/exit cancels it. It consumes the same kset stream produced by cache write allocation and updates the dirty tail consumed by cache recovery/status. It submits writes through the backing device abstraction, sharing error paths and flush behavior with normal backing I/O.

## Risks
A writeback error prevents dirty-tail advancement and causes retry, so persistent errors can produce repeated workqueue activity. Treating unreadable or invalid kset metadata as clean avoids crashes but can hide corruption by stopping writeback at that point. The writeback tree is cleared on decode errors; callers rely on a later retry to reconstruct state. Dirty-tail movement must remain under `dirty_tail_lock`, or status/recovery could observe inconsistent segment/offset pairs.

## Test/Build Signals
Build coverage comes from dm-pcache compilation. Runtime signals include dirty data reaching the backing device after delayed work, dirty-tail persistence across reloads, retry behavior after injected backing write failures, correct handling of last-kset segment transitions, and no pending writeback work after target teardown.
