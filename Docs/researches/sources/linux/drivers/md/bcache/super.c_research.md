# Research: sources/linux/drivers/md/bcache/super.c

## Purpose
`super.c` is the bcache setup, registration, teardown, and metadata I/O core. It reads and validates bcache superblocks, writes backing-device and cache-device superblocks, manages cache-set UUID and priority metadata, creates block devices, attaches/detaches cached devices and flash-only volumes, and owns module init/exit plus the `/sys/fs/bcache/register*` registration entry points.

## Important APIs/data structures
Key exported or cross-file APIs include `bch_write_bdev_super()`, `bcache_write_super()`, `bch_uuid_write()`, `bch_prio_write()`, `bcache_device_stop()`, `bch_cached_dev_run()`, `bch_cached_dev_attach()`, `bch_cached_dev_detach()`, `bch_flash_dev_create()`, `bch_cached_dev_error()`, `bch_cache_set_error()`, `bch_cache_set_alloc()`, `bch_cache_set_stop()`, `bch_cache_set_unregister()`, and release callbacks for cached devices, flash devices, caches, and cache sets.

Central state is held in `struct cache_sb`, `struct cache_sb_disk`, `struct cached_dev`, `struct bcache_device`, `struct cache`, `struct cache_set`, `struct uuid_entry`, `struct bucket`, and `struct prio_set`. Global coordination uses `bch_register_lock`, `bch_cache_sets`, `uncached_devices`, `unregister_wait`, the bcache major number, an IDA for minor allocation, and workqueues `bcache_wq`, `bch_flush_wq`, and `bch_journal_wq`.

## Control flow
Registration starts at `register_bcache()`: the path from sysfs is copied, opened read-only, parsed by `read_super()`, reopened read-write with a holder object, then routed to `register_bdev()` for backing devices or `register_cache()` for cache devices. Optional async registration queues a delayed worker that invokes the same registration paths.

Superblock reading validates offset, magic, checksum, UUIDs, versions, feature bits, block and bucket sizes, journal bucket layout, device capacity, and cache-set cardinality. Superblock writing funnels through `__write_super()`, with separate completion and closure paths for backing devices and cache devices.

Cache set startup runs through `register_cache_set()` and `run_cache_set()`. A clean synced cache set reads journal entries, priorities, the btree root, UUID metadata, runs btree checks and recovery, starts allocator and GC threads, writes the superblock, attaches pending backing devices, and starts flash volumes. Unsynced cache devices are initialized by creating journal buckets, priorities, UUID metadata, and a new btree root before marking the cache synchronized.

Cached device attachment validates set UUIDs, duplicate UUIDs, block-size compatibility, stale/dirty state, UUID table slots, writeback thread creation, dirty-sector initialization, and block-device exposure. Detach and unregister paths use closures to stop I/O, flush writeback, update UUID state, unlink sysfs and holder relationships, stop kthreads, and eventually release embedded bios and block-device references.

## Dependencies
This file depends heavily on local bcache subsystems from `bcache.h`, `btree.h`, `debug.h`, `extents.h`, `request.h`, `writeback.h`, and `features.h`. It calls allocator, journal, btree, GC, accounting, request, feature, and debug helpers defined outside this file. Kernel dependencies include block-device APIs, bios, kobjects/sysfs, folios, kthreads, workqueues, notifier blocks, debugfs, IDA, random UUID generation, and module parameters.

## Integration points
The sysfs registration files created under the global `bcache` kobject are the user entry point. Device kobjects are used by `sysfs.c` through `bch_cached_dev_ktype`, `bch_flash_dev_ktype`, `bch_cache_set_ktype`, `bch_cache_set_internal_ktype`, and `bch_cache_ktype`. Request processing integrates through the block-device operations tables for cached and flash devices. Writeback integrates through `bch_cached_dev_writeback_start()`, `bch_writeback_queue()`, `bch_sectors_dirty_init()`, and dirty superblock state changes. Reboot integration uses a high-priority reboot notifier to reject new registrations and wait for cache sets and pending devices to unregister.

## Risks
The file is concurrency-sensitive: `bch_register_lock`, closure lifetimes, embedded superblock bios, kthread shutdown, sysfs callbacks, and reboot handling must align to avoid use-after-free or deadlock. Registration has many ownership transfers for `struct file`, folio-backed superblock memory, holder objects, kobjects, and module references. Dirty writeback state is persisted asynchronously in several paths, with comments noting places where synchronous writes would be preferable. Cache-set error handling can detach or stop devices depending on dirty state and `stop_when_cache_set_failed`, so policy mistakes risk data loss or unexpected availability changes. Feature handling rejects unknown feature bits and forces read-only behavior for obsolete large-bucket layout, making userspace tooling compatibility important.

## Test/build signals
Build coverage needs the bcache module and its local headers; this file references symbols from multiple bcache objects and should fail link/build if registration, btree, journal, or request interfaces drift. Runtime signals include successful writes to `/sys/fs/bcache/register`, creation of `/dev/bcache*`, sysfs symlinks between backing/cache devices and sets, journal/prio/UUID reads during cache-set bring-up, clean detach/unregister, and reboot-time shutdown logs. Fault-oriented tests should exercise bad superblocks, duplicate registrations, dirty attach/detach, cache-set I/O-disable paths, async registration, and module unload after pending metadata I/O.
