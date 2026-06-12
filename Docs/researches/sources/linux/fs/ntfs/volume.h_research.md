# Research: sources/linux/fs/ntfs/volume.h

## Purpose
This header defines the legacy NTFS in-memory volume state and inline helpers for volume flags, free-space counters, dirty-cluster reservations, and bitmap page accounting.

## Important APIs/Data Structures
`struct ntfs_volume` is the central per-mount structure. It stores VFS back-pointers, mount options, geometry, system inode references, volume version/flags, upcase and attrdef tables, allocation cursors, NLS state, wait queues, atomic free-space counters, dirty cluster reservations, and background work. The `NV_*` enum defines internal flags. `DEFINE_NVOL_BIT_OPS` emits `NVol*`, `NVolSet*`, and `NVolClear*` helpers. The header declares `ntfs_available_clusters_count()` and `get_nr_free_clusters()`.

## Control Flow
The inline counter helpers wait for `NVolFreeClusterKnown` before mutating free cluster or per-page empty-bit counts. MFT-record counter helpers return early if free clusters are not known. Dirty-cluster helpers atomically reserve and release pending allocation space, saturating release at zero.

## Dependencies
The header depends on kernel rwsems, wait queues, workqueues, uid/gid types, error sequence tracking, and local `layout.h` for NTFS on-disk structures and constants.

## Integration Points
`super.c` allocates and initializes this structure during fs-context creation and mount. Allocation, inode, directory, and write paths consume flags such as case sensitivity, hidden/system-file display, discard, sparse-disable, shutdown, and error state. Free-space accounting integrates with background work and statfs.

## Risks
Many helpers can sleep on `free_waitq`, so they must not be called from atomic contexts before free-space discovery completes. Flag semantics are shared across the driver; adding or reordering flags requires care because generated helpers are name-based but stored in one bitset. Atomic counters must stay coherent with bitmap updates and delayed allocation reservations.

## Test/Build Signals
Build coverage should validate all generated inline helpers. Runtime signals include mount option propagation, statfs correctness, delayed allocation reservation accounting, hidden/system file filtering, sparse/discard behavior, and shutdown/error handling.
