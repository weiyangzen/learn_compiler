# Research: sources/linux/drivers/md/bcache/sysfs.c

## Purpose
`sysfs.c` implements bcache's sysfs control and status surfaces. It exposes readable statistics and writable controls for cached backing devices, flash-only volumes, cache sets, cache-set internal diagnostics, and individual cache devices.

## Important APIs/data structures
The file defines the kobject types consumed by `super.c`: `bch_cached_dev_ktype`, `bch_flash_dev_ktype`, `bch_cache_set_ktype`, `bch_cache_set_internal_ktype`, and `bch_cache_ktype` through the `KTYPE()` macro. It also defines many `struct attribute` instances using `read_attribute`, `write_attribute`, and `rw_attribute`.

Important helper/data concepts include string option arrays for cache mode, readahead policy, stop-on-cache-failure policy, replacement policy, and error policy; `bch_snprint_string_list()` for option rendering; `bset_stats_op` for btree bset statistics; and show/store bodies for `struct cached_dev`, `struct bcache_device`, `struct cache_set`, and `struct cache`.

## Control flow
For cached devices, `__bch_cached_dev_show()` formats cache mode, writeback state and tuning, dirty data, stripe data, running/state fields, label, backing-device name, and UUID. `__cached_dev_store()` parses sysfs input and updates writeback tuning, cache mode, readahead policy, labels, I/O disable state, attach/detach/stop actions, stats clearing, and running state. The wrapper `bch_cached_dev_store()` serializes with `bch_register_lock` and performs follow-up actions for writeback thread wakeups and delayed rate updates.

Flash volume sysfs exposes data checksum state, logical size, label, and unregister. Size and label changes update the cache-set UUID table, and unregister sets detaching before stopping the device.

Cache-set sysfs shows geometry, btree/cache usage, time statistics, error policy, congestion thresholds, writeback counters, feature bits, debug flags, and I/O-disable state. Stores can unregister or stop the set, toggle synchronous state, create flash volumes, clear stats, trigger GC, prune cache, adjust error policy and limits, set journal delay, and toggle internal debug or GC controls. The internal kobject delegates to the cache-set show/store path but exposes a larger diagnostic attribute list.

Cache-device sysfs shows bucket/block geometry, bytes written, I/O errors, replacement policy, and priority distribution statistics. Stores update replacement policy and clear counters.

## Dependencies
This file depends on `bcache.h`, `sysfs.h`, `btree.h`, `request.h`, `writeback.h`, and `features.h`. It calls `bch_write_bdev_super()`, `bcache_write_super()`, `bch_uuid_write()`, `bch_cached_dev_attach()`, `bch_cached_dev_detach()`, `bcache_device_stop()`, `bch_flash_dev_create()`, `force_wake_up_gc()`, `bch_refill`/btree stat helpers, accounting helpers, feature printers, and writeback helpers. Kernel dependencies include sysfs/kobject APIs, block device formatting, sorting, atomics, work scheduling, and kobject uevents.

## Integration points
The ktypes are installed on objects allocated and registered in `super.c`. Writeback attributes integrate with `writeback.c` through rate parameters, `bch_writeback_queue()`, `BCACHE_DEV_WB_RUNNING`, and delayed work scheduling. Feature attributes integrate with `features.h`. Btree and cache usage attributes integrate with btree, GC, shrinker, and allocator state. Label writes emit uevents so userspace can observe bcache label changes.

## Risks
Many stores mutate live cache/writeback behavior, so locking and reboot exclusion matter. The file blocks user-space stores while `bcache_is_reboot` is true, but individual show paths still read live state. Sysfs parsing clamps many values, but cross-field ordering for writeback fragmentation terms depends on current neighboring values. Label handling copies up to `SB_LABEL_SIZE` and emits the input string, so newline and termination behavior must remain consistent. Priority-stat rendering allocates memory proportional to bucket count and sorts under a snapshot collected with the bucket lock. Store callbacks that call into unregister/stop paths must avoid deadlocks with `bch_register_lock`.

## Test/build signals
Build signals include successful macro expansion of all generated attributes and ktypes, and matching release/show/store names for the `KTYPE()` macro. Runtime tests should inspect expected attributes under cached devices, cache devices, flash volumes, and cache sets; write valid and invalid values; verify persistence of cache mode, labels, synchronous state, and replacement policy; and confirm writeback attributes wake or schedule the writeback machinery. Diagnostic paths can be checked through `priority_stats`, `bset_tree_stats`, feature-bit files, and clear-stats behavior.
