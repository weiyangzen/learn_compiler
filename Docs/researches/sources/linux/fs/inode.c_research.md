# Research: sources/linux/fs/inode.c

## Purpose
This file implements the VFS inode cache core: inode allocation and destruction, hash-table lookup, superblock inode lists, LRU shrinking, eviction, reference dropping, inode numbering, timestamp updates, privilege stripping on writes, direct-I/O wait helpers, special-inode initialization, ownership helpers, and inode-cache boot initialization.

## Important APIs/Data Structures
- `inode_hashtable`, `inode_hash_lock`, `i_hash_mask`, and `i_hash_shift` implement global inode cache lookup keyed by superblock and inode/hash value.
- Per-CPU `nr_inodes` and `nr_unused` track inode cache statistics; sysctl and debugfs expose inode and multigrain timestamp counters.
- `inode_init_always_gfp()`, `inode_init_once()`, `alloc_inode()`, `new_inode()`, `destroy_inode()`, and `__destroy_inode()` manage inode object lifecycle.
- `iget_locked()`, `iget5_locked()`, `iget5_locked_rcu()`, `inode_insert5()`, `ilookup*()`, `find_inode*()`, `insert_inode_locked*()`, and `igrab()` implement cache lookup, insertion, and reference acquisition.
- `iput()`, `iput_final()`, `evict()`, `evict_inodes()`, and `prune_icache_sb()` control last-reference behavior, filesystem eviction, and shrinker reclamation.
- `inode_update_time()`, `generic_update_time()`, `touch_atime()`, `current_time()`, `inode_set_ctime_current()`, and `inode_set_ctime_deleg()` implement timestamp behavior, including multigrain timestamp handling.
- `file_remove_privs()`, `file_modified()`, and `kiocb_modified()` perform write-side setuid/capability stripping and ctime/mtime updates.

## Control Flow
Boot initializes the inode hash early if possible through `inode_init_early()` and creates the slab cache in `inode_init()`. Allocating an inode calls filesystem-specific `s_op->alloc_inode()` or the generic slab, then `inode_init_always()` initializes locks, address-space state, ownership defaults, file operations, counters, LSM state, and mapping flags. `new_inode()` also links the inode onto the superblock inode list.

Lookup flows hash by superblock and key. `find_inode()` and `find_inode_fast()` scan under RCU, skip nonmatching inodes, wait and retry on `I_FREEING` or `I_WILL_FREE`, reject `I_CREATING`, and take a reference before returning. `iget_locked()` and `iget5_locked()` allocate and insert a new `I_NEW` inode if lookup misses; callers fill it in and call `unlock_new_inode()`. Insert helpers handle races by waiting on competing new inodes or returning `-EBUSY`.

Reference dropping flows through `iput()`. If the count will not hit zero, it decrements and returns. On the last reference, it syncs lazytime if needed, calls `iput_final()`, asks `drop_inode()` or `inode_generic_drop()` whether to evict, places clean live inodes on the LRU when possible, or marks them `I_FREEING`/`I_WILL_FREE`, removes them from LRU, and calls `evict()`. `evict()` detaches writeback/list/hash state, waits for writeback and LRU isolation, calls filesystem `evict_inode()` or truncates page cache and clears the inode, wakes waiters, and destroys the object through RCU.

The shrinker path isolates clean unused inodes from the LRU with `inode_lru_isolate()`, handles recently referenced inodes by rotating them, invalidates page cache when necessary, marks reclaimable inodes `I_FREEING`, and frees them outside the LRU lock. Timestamp paths first decide whether updates are needed, respect noatime/nodiratime/relatime/lazytime/idmap restrictions, and mark dirty only when required. Write modification helpers remove privileged bits/capability xattrs and update ctime/mtime under the caller's inode lock.

## Dependencies
This file depends on broad VFS infrastructure: superblocks, address spaces, writeback, list_lru shrinkers, security hooks, fsnotify, file locks, fsverity, mount/idmap helpers, quota/writeback dirtying, debugfs/sysctl, cdev/block/pipe special file operations, RCU, slab allocation, memblock hash allocation, timekeeping, and tracepoints.

## Integration Points
Nearly every filesystem relies on these exports for inode creation, lookup, eviction, link-count maintenance, timestamp updates, ownership setup, special file creation, direct-I/O serialization, and write-side metadata changes. Sysctl exposes `/proc/sys/fs/inode-nr` and `inode-state`; debugfs may expose multigrain timestamp counters. `fs/internal.h` exposes selected internal helpers such as `prune_icache_sb()` and `dentry_needs_remove_privs()`.

## Risks
Lock ordering is central: inode hash, superblock inode list, inode lock, writeback locks, and LRU locks have documented ordering requirements that must not be inverted. `I_NEW`, `I_CREATING`, `I_FREEING`, `I_WILL_FREE`, `I_CLEAR`, and `I_LRU_ISOLATING` transitions coordinate waiters and reclaim; incorrect transitions can expose partially initialized inodes or free live ones. Last-reference handling can sleep and can invoke filesystem callbacks. Multigrain timestamp cmpxchg behavior is intentionally race-tolerant but subtle. Write-side privilege stripping must honor idmapped mounts and nowait semantics.

## Test/Build Signals
Build signals are universal VFS compilation and exported-symbol consumers linking. Runtime signals include inode-cache sysctl correctness, stress lookup races with concurrent create/delete, unmount eviction, shrinker reclaim under memory pressure, lazytime and multigrain timestamp tests, atime policy tests, setuid/setgid/capability stripping on writes, direct-I/O truncate waits, special inode creation for char/block/fifo/socket modes, and lockdep coverage for inode and mapping locks.
