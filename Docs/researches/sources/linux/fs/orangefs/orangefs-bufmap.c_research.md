# Research: sources/linux/fs/orangefs/orangefs-bufmap.c

## Purpose
This file manages the shared buffer map used for OrangeFS I/O between kernel and userspace. It pins the daemon-provided user memory, partitions it into fixed descriptors, allocates/free slots for file I/O and readdir, and copies data between kernel iov iterators and mapped folios.

## Important APIs and Data Structures
Public APIs include `orangefs_bufmap_size_query()`, `orangefs_bufmap_initialize()`, `orangefs_bufmap_finalize()`, `orangefs_bufmap_run_down()`, `orangefs_bufmap_get()`, `orangefs_bufmap_put()`, `orangefs_readdir_index_get()`, `orangefs_readdir_index_put()`, `orangefs_bufmap_copy_from_iovec()`, and `orangefs_bufmap_copy_to_iovec()`. Key internal structures are `struct slot_map`, `struct orangefs_bufmap_desc`, and `struct orangefs_bufmap`. Slot maps track counts, wait queues, and bitmaps for read/write descriptors and readdir indices.

## Control Flow
Initialization validates daemon-supplied alignment, total size, descriptor size, descriptor count, and page divisibility. It allocates bookkeeping, pins user pages with `pin_user_pages_fast()`, groups pages into folios, divides folios among descriptors, detects a fast path for descriptors backed by two 2 MiB folios, installs the active map, and wakes slot waiters. Slot allocation waits interruptibly with timeouts until a descriptor is free or the map is installed; slot release clears the bitmap and wakes waiters. Finalize marks maps killed, while run-down waits for outstanding slots to return, unpins pages, clears the global map, and frees storage. Copy helpers map each folio locally and use `copy_from_iter()` or `copy_to_iter()`, with an optimized two-2MiB-folio path.

## Dependencies
The file depends on user-page pinning, folio APIs, bitmap allocation, wait queues, spinlocks, iov iterators, OrangeFS device map descriptors, OrangeFS readdir descriptor constants, and timeout globals from `orangefs-kernel.h`.

## Integration Points
The device ioctl `ORANGEFS_DEV_MAP` calls `orangefs_bufmap_initialize()`. File I/O in `file.c` and address-space I/O in `inode.c` reserve read/write slots and copy data through the map. Directory reads reserve readdir indices in `dir.c`. Daemon shutdown in `devorangefs-req.c` finalizes and runs down the map.

## Risks
Pinned userspace memory is a sensitive resource and must be unpinned exactly once. Initialization rollback must free partial descriptor allocations and unpin pages under memory pressure. Slot state uses negative counts to represent not-installed or dying states, so wakeup logic is subtle. Copy helpers assume a live global map and valid slot index from callers. Folio grouping must handle both THP-backed and page-backed mappings correctly.

## Test and Build Signals
Build requires folio, GUP, bitmap, and iov iterator APIs. Runtime tests should cover valid and invalid map descriptors, daemon restart while slots are outstanding, slot timeout and interrupt behavior, reads and writes larger than one descriptor, THP fast path and non-THP fallback, readdir index allocation, and cleanup leak checks after daemon exit.
