# Research: sources/linux/security/integrity/ima/ima_iint.c

## Purpose
This file owns allocation, lookup, initialization, and RCU freeing of IMA per-inode integrity cache objects.

## Important APIs/data structures
- Static `ima_iint_cache` is a `kmem_cache` for `struct ima_iint_cache`.
- `ima_iint_find()` returns an inode's existing IMA cache only when `S_IMA` is set.
- `ima_inode_get()` finds or allocates a cache while the caller holds inode locking.
- `ima_inode_free_rcu()` frees cache data from the inode security blob.
- `ima_iintcache_init()` creates the slab cache.

## Control flow
Allocation initializes digest pointer, metadata version, flags, appraisal statuses, measured PCRs, mutex, and lockdep class based on filesystem stack depth. `ima_inode_get()` marks the inode with `S_IMA` and stores the cache pointer in the LSM blob. RCU free obtains the pointer from the inode security blob and releases hash memory, mutex, and slab object.

## Dependencies
The file depends on IMA blob accessors from `ima.h`, slab allocation, mutexes, inode flags, and optional lockdep.

## Integration points
`ima_main.c` allocates caches during measurement/appraisal and registers `ima_inode_free_rcu` as an LSM hook. `ima_appraise.c` and `ima_api.c` read/write cache state.

## Risks
Callers must hold appropriate inode locking when allocating new caches. Stacked filesystems require lockdep class annotation to avoid false positives. Failure to free `ima_hash` would leak per-inode digest memory.

## Test/build signals
Build requires IMA LSM blob sizing. Runtime tests should exercise inode allocation/free, repeated lookup, overlayfs/stacked filesystem paths, and cache reset on file/xattr changes.
