# Research: sources/linux/drivers/md/bcache/writeback.c

## Purpose
`writeback.c` implements bcache background writeback. It scans the btree for dirty cached extents, reads dirty data from cache, writes it to the backing device, marks keys clean, maintains per-stripe dirty accounting, initializes dirty counters at attach/startup, and controls writeback rate through a PI-style controller.

## Important APIs/data structures
Externally used functions include `bcache_dev_sectors_dirty_add()`, `bch_sectors_dirty_init()`, `bch_cached_dev_writeback_init()`, and `bch_cached_dev_writeback_start()`. Internal helpers include `__calc_target_rate()`, `__update_writeback_rate()`, `update_writeback_rate()`, `writeback_delay()`, `read_dirty()`, `write_dirty()`, `write_dirty_finish()`, `refill_full_stripes()`, `refill_dirty()`, and `bch_writeback_thread()`.

Important structures include `struct dirty_io`, `struct sectors_dirty_init`, `struct bch_dirty_init_state`, `struct dirty_init_thrd_info`, `struct keybuf_key`, `struct keybuf`, `struct cached_dev`, `struct bcache_device`, `struct cache_set`, `struct bkey`, and `struct bch_ratelimit`.

## Control flow
`bch_cached_dev_writeback_init()` sets defaults and initializes semaphores, rwsem, keybuf, rate parameters, and delayed work. `bch_cached_dev_writeback_start()` allocates a writeback workqueue, holds a cached-device reference, creates the writeback kthread, marks writeback running, schedules rate updates, and wakes the thread.

The rate update delayed work sets a running flag, exits if writeback is stopped or cache I/O is disabled, optionally sets maximum rate when the cache set is idle, otherwise takes `writeback_lock` and updates proportional/integral rate state. Fragmentation-sensitive logic can raise the proportional term when dirty data occupies too many buckets. The work reschedules itself while writeback remains active.

The writeback thread sleeps until dirty data exists and writeback is enabled, scans dirty keys with `refill_dirty()`, marks the backing superblock clean when a full scan finds no dirty keys, handles detach by clearing the set UUID and state, optionally wakes GC after writeback, then calls `read_dirty()` to process queued dirty keys. `read_dirty()` batches up to five contiguous dirty keys or a size cap, allocates `dirty_io`, reads data from cache, and chains asynchronous closure callbacks to write to the backing device in key order. Completion clears dirty key bits through btree insertion and updates success/failure counters.

Dirty-sector accounting is updated by `bcache_dev_sectors_dirty_add()`, which maps extent offsets to stripes, updates atomic dirty sector counters, toggles full-stripe bits, and accounts flash-only dirty sectors. `bch_sectors_dirty_init()` walks btree keys for a device, using multiple helper threads when the root has child nodes, to rebuild dirty stripe counters.

## Dependencies
The file depends on `bcache.h`, `btree.h`, `debug.h`, `writeback.h`, kernel kthreads, workqueues, local clocks, bios, semaphores/rwsems, and bcache trace events. It calls btree mapping/insertion/refill helpers, keybuf helpers, bucket/pointer helpers, cache/backing I/O error counters, `bch_bio_map()`, `bch_bio_alloc_pages()`, `bch_write_bdev_super()`, `force_wake_up_gc()`, and closure helpers.

## Integration points
`super.c` starts and stops writeback during cached-device attach/detach/free and calls `bch_sectors_dirty_init()` after attachment. `writeback.h` exposes admission and queue helpers used by request paths. `sysfs.c` exposes tuning knobs and toggles for writeback percent, running state, rate parameters, delay, and fragmentation consideration. Tracepoints exported by `trace.c` record writeback and collision events. Btree, journal, and GC subsystems observe clean-key insertion, dirty counters, and optional auto-GC wakeups.

## Risks
The writeback path is highly asynchronous and order-sensitive. `write_dirty()` uses a sequence counter and closure wait list to preserve backing writes in key order. Failure paths use the dirty bit as an error signal, so read or write errors change later cleanup behavior. Memory allocation in `read_dirty()` can drop a key from the keybuf and continue, with a comment noting lack of mempools. Dirty stripe accounting must not underflow or exceed stripe bounds. The rate controller includes integral windup prevention and idle max-rate logic that depends on timing and attached-device counts. Detach waits for dirty data to drain and persists state changes, making shutdown races especially important.

## Test/build signals
Build signals include successful linkage against btree, keybuf, closure, and trace APIs. Runtime tests should exercise writeback mode writes, dirty counter initialization after attach, rate updates through sysfs, detach while dirty, cache I/O error handling, backing write errors, full-stripe refill behavior for expensive partial stripes, and auto-GC after high dirty usage. Counters `writeback_keys_done`, `writeback_keys_failed`, dirty-data sysfs output, and trace events provide observable signals.
