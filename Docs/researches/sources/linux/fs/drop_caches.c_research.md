# Research: sources/linux/fs/drop_caches.c

## Purpose
This file implements the `/proc/sys/vm/drop_caches` sysctl used to manually drop page cache and/or slab cache state.

## Important APIs/Data Structures
The central state is `static int sysctl_drop_caches`. `drop_pagecache_sb()` invalidates cached pages for inodes on a superblock. `drop_caches_sysctl_handler()` parses writes and triggers pagecache or slab dropping. `drop_caches_table` registers the writable sysctl entry with min/max values 1 and 4.

## Control Flow
At fs init, `init_vm_drop_caches_sysctls()` registers the `vm/drop_caches` sysctl. A write is parsed by `proc_dointvec_minmax()`. Bit 1 drains LRU additions, iterates all superblocks, and invalidates inode mappings. Bit 2 calls `drop_slab()`. Bit 4 suppresses future informational logging. Pagecache dropping walks superblock inode lists under locks, skips freeing/new inodes, temporarily references eligible inodes, invalidates pages outside the list lock, and reschedules to avoid soft lockups.

## Dependencies
It depends on VFS superblock/inode lists, page cache invalidation, writeback/mm helpers, sysctl registration, slab dropping, VM event counters, and `fs/internal.h`.

## Integration Points
The sysctl is visible under the VM sysctl namespace and affects all mounted superblocks. VM statistics record `DROP_PAGECACHE` and `DROP_SLAB` events for observability.

## Risks
This is a manual global cache eviction path and can cause major performance disruption. It intentionally does not write back dirty data; callers are expected to sync first if they need clean cache drop behavior. Inode list walking must balance references and locks carefully to avoid freeing or using invalid inodes.

## Test/Build Signals
Build signals include sysctl and VFS helper availability. Runtime signals include `/proc/sys/vm/drop_caches` accepting values 1 through 4, expected printk on first use unless bit 4 is set, VM event counters incrementing, slab/pagecache memory decreasing, and no lockdep or reference warnings while iterating superblocks.
