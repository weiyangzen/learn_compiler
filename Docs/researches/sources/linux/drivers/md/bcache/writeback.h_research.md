# Research: sources/linux/drivers/md/bcache/writeback.h

## Purpose
`writeback.h` declares bcache writeback thresholds, dirty-counter initialization structures, dirty-sector helper functions, and inline decision logic used by request and lifecycle code to decide when writes should be cached in writeback mode and when the writeback thread should wake.

## Important APIs/data structures
Important constants include default and maximum writeback cutoffs, max writebacks and write size per pass, writeback rate update defaults, auto-GC dirty threshold, fragmentation thresholds, dirty-init thread limits, and `WRITEBACK_SHARE_SHIFT`.

Important structs are `struct dirty_init_thrd_info` and `struct bch_dirty_init_state`, which coordinate multi-thread dirty-counter initialization. Important inline functions are `bcache_dev_sectors_dirty()`, `offset_to_stripe()`, `bcache_dev_stripe_dirty()`, `should_writeback()`, `bch_writeback_queue()`, and `bch_writeback_add()`. Extern declarations include `bch_cutoff_writeback`, `bch_cutoff_writeback_sync`, `bcache_dev_sectors_dirty_add()`, `bch_sectors_dirty_init()`, `bch_cached_dev_writeback_init()`, and `bch_cached_dev_writeback_start()`.

## Control flow
`should_writeback()` rejects non-writeback cache modes, detaching devices, overly full cache sets, and discards. It forces writeback for dirty partial stripes when partial stripes are expensive, otherwise rejects would-skip writes, and accepts synchronous, metadata/priority, or low-cache-use writes. `bch_writeback_add()` transitions a cached device to dirty state, persists the backing-device superblock dirty state if needed, and wakes the writeback thread. `bcache_dev_stripe_dirty()` checks whether any stripe overlapped by a request already has dirty sectors.

## Dependencies
The header depends on bcache core types from included context: `struct cached_dev`, `struct bcache_device`, `struct cache_set`, `struct bio`, `struct cache_sb`, atomic dirty stripe arrays, bcache state bits, cache mode constants, and `bch_write_bdev_super()`. It also uses kernel helpers such as `do_div()`, `unlikely()`, `bio_op()`, `REQ_OP_DISCARD`, `op_is_sync()`, and request flag constants.

## Integration points
Request handling uses `should_writeback()` and `bch_writeback_add()` to decide and record writeback-mode writes. `super.c` owns module parameters for cutoff thresholds and starts/stops writeback facilities. `sysfs.c` exposes writeback tuning and dirty state. `writeback.c` implements the extern functions and consumes the initialization state structures.

## Risks
`offset_to_stripe()` validates stripe indexes and returns `-EINVAL` on out-of-range offsets; callers must handle that failure. `bcache_dev_stripe_dirty()` increments stripes while scanning, so correctness depends on request ranges and stripe accounting. `bch_writeback_add()` writes the backing superblock asynchronously and contains a comment that synchronous persistence would be preferable. `should_writeback()` combines cache fullness, sync flags, dirty stripes, and would-skip behavior; policy changes can affect data safety and performance.

## Test/build signals
Compile coverage requires request paths, sysfs, `super.c`, and `writeback.c` to agree on field names and state bits. Runtime signals include writes switching the backing-device state to dirty, writeback thread wakeups, correct cutoff behavior when cache `in_use` crosses thresholds, partial-stripe writeback decisions, and accurate dirty-sector sysfs output.
