# Research: sources/linux/fs/ntfs/lcnalloc.h

## Purpose

`lcnalloc.h` declares the NTFS cluster allocation/deallocation interface and the allocation-zone identifiers used by the implementation in `lcnalloc.c`. It provides public wrappers for freeing clusters from inode runlists and explicit runlists while documenting required locking.

## Important APIs/Data Structures

- Zone enum:
  - `FIRST_ZONE` and `LAST_ZONE` for sanity checks.
  - `MFT_ZONE` for allocating clusters reserved for `$MFT`.
  - `DATA_ZONE` for normal data allocation.
- `ntfs_cluster_alloc()` allocates a requested cluster count and returns a runlist.
- `__ntfs_cluster_free()` is the lower-level free routine with an `is_rollback` parameter.
- `ntfs_cluster_free()` is the normal inline wrapper around `__ntfs_cluster_free(..., false)`.
- `ntfs_cluster_free_from_rl_nolock()` frees clusters from an explicit runlist when the LCN bitmap is already locked.
- `ntfs_cluster_free_from_rl()` wraps the nolock variant with NOFS context and `vol->lcnbmp_lock` acquisition.

## Control Flow

The header itself has only inline wrapper flow:

1. `ntfs_cluster_free()` forwards normal frees to `__ntfs_cluster_free()` with rollback disabled.
2. `ntfs_cluster_free_from_rl()` saves NOFS allocation state, takes the LCN bitmap write lock, calls `ntfs_cluster_free_from_rl_nolock()`, releases the lock, restores allocation state, and returns the result.

The documented external flow requires callers to lock the inode runlist before `ntfs_cluster_free()` because runlist fragments may be mapped or inspected during freeing.

## Dependencies

- Includes `<linux/sched/mm.h>` for `memalloc_nofs_save()` and `memalloc_nofs_restore()`.
- Includes `attrib.h`, which provides NTFS inode, volume, runlist, and attribute search context declarations needed by prototypes.
- Depends on `struct ntfs_volume`, `struct ntfs_inode`, `struct ntfs_attr_search_ctx`, and `struct runlist_element`.

## Integration Points

- `lcnalloc.c` defines the declared routines.
- Attribute allocation and truncation code use `ntfs_cluster_alloc()` and `ntfs_cluster_free()`.
- Rollback paths use `__ntfs_cluster_free()` internally with `is_rollback=true`.
- Code that already has a standalone runlist and a locked runlist can use `ntfs_cluster_free_from_rl()` or, if it already holds the LCN bitmap lock, the nolock variant.

## Risks

- The locking contract is part of the API. Calling `ntfs_cluster_free()` without the inode runlist write lock can race runlist mapping or mutation.
- Calling the nolock variant without holding `vol->lcnbmp_lock` can corrupt the LCN bitmap under concurrent allocation.
- The header exposes `__ntfs_cluster_free()` even though `is_rollback` is intended for internal use; external callers should prefer `ntfs_cluster_free()`.
- `ntfs_cluster_free()` does not modify the caller's runlist; callers must separately remove, split, or mark freed ranges as sparse.

## Test/Build Signals

- Compile tests should verify users see the correct prototypes and inline wrappers.
- Locking tests or lockdep traces should validate that callers hold the required runlist and bitmap locks.
- Runtime signals are provided by successful allocate/free/truncate/delete flows with matching LCN bitmap and free-cluster accounting.
