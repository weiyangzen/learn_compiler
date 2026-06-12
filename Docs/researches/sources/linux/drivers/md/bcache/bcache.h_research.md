# Research: sources/linux/drivers/md/bcache/bcache.h

## Purpose
This is the central internal bcache header. It documents the high-level architecture and declares the primary in-memory structures, helper macros, inline functions, and cross-file APIs used by the bcache implementation.

## Important APIs/Data Structures
Core structures include `struct bucket`, `struct keybuf`, `struct bcache_device`, `struct cached_dev`, `struct cache`, `struct cache_set`, `struct bbio`, and `struct detached_dev_io_private`. It defines GC mark fields, cache-set flags, allocation reserves, bucket/sector conversion helpers, pointer validation helpers, checksum helpers, error macros, and many cross-file function declarations for I/O, allocation, superblock handling, btree cache, registration, debug, and request paths.

## Control Flow
The header itself does not execute control flow, but it encodes major lifecycle relationships: cache sets own cache devices and attached backing devices; cached devices can attach/detach independently; allocators and GC synchronize through bucket locks and wait queues; closures coordinate asynchronous I/O and shutdown. Inline helpers such as `closure_bio_submit()` and `cached_dev_get()/put()` participate directly in runtime paths.

## Dependencies
It includes block, closure, kobject, list, mutex, rb-tree, rwsem, refcount, workqueue, and kthread headers, plus bcache headers `bcache_ondisk.h`, `bset.h`, `util.h`, `journal.h`, and `stats.h`.

## Integration Points
Nearly every bcache source file includes this header. It connects on-disk key formats to in-memory bucket/cache-set state and defines the public internal function contracts for allocator, btree, journal, superblock, sysfs, request, writeback, debug, and moving-GC modules.

## Risks
Because this file is widely included, duplicated or malformed fields affect the entire bcache build. The local source contains a duplicated `struct gendisk *disk;` member and a duplicated comment opener near `search_inflight`, both of which should be treated as source-integrity/build warnings. Concurrency fields are densely packed and require careful lock/refcount discipline.

## Test/Build Signals
Any bcache build compiles this header through most implementation files. Useful validation includes sparse/lockdep builds, `CONFIG_BCACHE_DEBUG`, and runtime attach/detach/writeback/GC scenarios that exercise the structure contracts.
