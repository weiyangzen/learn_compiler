# Research: sources/linux/fs/dcache.c

## Purpose
Implements the Linux VFS dentry cache: allocation, lookup, aliasing, reference dropping, pruning, rename/move support, mountpoint invalidation, and early VFS cache initialization. It is the central cache layer that ties path names to inodes while preserving RCU path-walk and rename concurrency semantics.

## Important APIs/Data Structures
Public entry points include `d_alloc`, `d_alloc_name`, `d_add`, `d_instantiate`, `d_lookup`, `__d_lookup_rcu`, `d_rehash`, `d_drop`, `d_delete`, `dput`, `dget_parent`, `d_find_alias`, `d_prune_aliases`, `shrink_dcache_parent`, `shrink_dcache_sb`, `shrink_dcache_for_umount`, `d_invalidate`, `d_move`, `d_exchange`, `d_splice_alias`, `d_obtain_alias`, `d_obtain_root`, `d_tmpfile`, and `vfs_caches_init*`.

Key state is split across the global `dentry_hashtable`, `in_lookup_hashtable`, per-superblock `s_dentry_lru`, per-inode `i_dentry` alias lists, the global `rename_lock` seqlock, per-dentry `d_lockref`, `d_seq`, `d_flags`, `d_hash`, `d_children`, `d_sib`, and optional external names in `struct external_name`. Per-CPU counters track total, unused, and negative dentries.

## Control Flow
Allocation starts in `__d_alloc`, which copies the name into inline or external storage, initializes locks/lists/operation flags, and increments dentry counters. `d_alloc` links the new dentry under a parent; `d_add` and `d_instantiate` attach an inode, update alias lists, set dentry type flags, and hash the entry.

Lookup is hash based. `d_hash_and_lookup` hashes names and applies filesystem `d_hash`; `d_lookup` protects against rename races with `rename_lock`; `__d_lookup` uses RCU plus per-dentry locking; `__d_lookup_rcu` is the path-walk fast path that returns a dentry plus sequence value for caller validation. Parallel lookup uses `d_alloc_parallel`, `DCACHE_PAR_LOOKUP`, `in_lookup_hashtable`, and wait queues to serialize concurrent misses for the same parent/name.

Lifetime management centers on `dput`. The fast path decrements `d_lockref` locklessly and retains reusable dentries on the LRU; the slow path calls `finish_dput`, `lock_for_kill`, and `__dentry_kill` to unhash, detach inode aliases, notify filesystem operations, unlink from parent children, and free via RCU. Shrinkers isolate unused dentries from list LRU into private dispose lists, then kill them with `shrink_dentry_list`.

Tree pruning and invalidation use `d_walk` under `rename_lock` retry logic to traverse child dentries while tolerating concurrent rename. `shrink_dcache_tree`, `shrink_dcache_parent`, `shrink_dcache_for_umount`, and `d_invalidate` collect unused children, wait for dying dentries when needed, detach submounts, and drop cache entries. Rename/move paths use `__d_move`, `d_move`, and `d_exchange` to unhash, swap/copy names, relink parent/child lists, rehash entries, and update sequence counters.

## Dependencies
Depends on core VFS types from `linux/fs.h`, inode and mount internals, lockref, RCU hlist/bl lists, list LRU, slab caches, sysctl/proc support, security hooks, fsnotify, fscrypt move handling, memblock hash allocation, and architecture word-at-a-time helpers when enabled.

## Integration Points
Path lookup, filesystem `->lookup`, exportfs/NFS filehandle recovery, tmpfile creation, mountpoint checks, unmount teardown, memory reclaim, and sysctl reporting all call into this file. Filesystems influence behavior through `struct dentry_operations` flags such as `d_hash`, `d_compare`, `d_revalidate`, `d_delete`, `d_prune`, `d_iput`, and `d_release`.

## Risks
The file is highly concurrency sensitive. Incorrect lock ordering among inode `i_lock`, dentry `d_lock`, hash bucket locks, list LRU locks, and `rename_lock` can deadlock or expose stale names. RCU lookup requires sequence validation before using returned dentries. Negative-dentry and LRU counters must stay aligned with `DCACHE_LRU_LIST` and `DCACHE_SHRINK_LIST`. Parallel lookup wakeups and `i_dir_seq` updates must remain paired or waiters can sleep indefinitely. Name storage refcounts must be preserved across rename snapshots and external-name swaps.

## Test/Build Signals
Build signals include exported dcache symbols resolving for VFS, filesystems, mount code, and init code. Runtime signals include clean path lookup under rename stress, correct negative lookup caching, no dentry leaks after unmount, shrinker reclaim progress under memory pressure, correct `/proc/sys/fs/dentry-state`, and stable behavior for exportable filesystems using `d_splice_alias`.
