# Research: sources/linux/fs/ceph/subvolume_metrics.c

## Purpose
This file implements CephFS per-subvolume I/O metric aggregation. It tracks read/write operation counts, bytes, and latency sums keyed by subvolume ID, supports snapshots for reporting, exposes debugfs-style dumping, and provides cache lifecycle functions for the metric rb-tree entries.

## Important APIs/Data Structures
- `struct ceph_subvol_metric_rb_entry` is the private rb-tree node containing the subvolume key and accumulated read/write counters.
- `ceph_subvolume_metrics_init()` initializes locks, rb-tree state, enable state, and debug counters.
- `ceph_subvolume_metrics_enable()` toggles collection and clears entries on disable.
- `ceph_subvolume_metrics_record()` records one read or write into the keyed entry.
- `ceph_subvolume_metrics_snapshot()` copies active entries into an array of `struct ceph_subvol_metric_snapshot`, optionally consuming the entries.
- `ceph_subvolume_metrics_dump()` emits a text table through `seq_file`.
- `ceph_subvolume_metrics_record_io()` converts inode/subvolume and ktime information into a metric record.

## Control Flow
Recording first rejects disabled tracking, unset subvolume IDs, zero size, or zero latency. On a valid record, it looks up the subvolume ID under `tracker->lock`; if missing, it drops the lock to allocate from `ceph_subvol_metric_entry_cachep`, then retries and inserts if no other CPU won the race. Counters are updated under the spinlock, while total read/write counters are updated atomically.

Snapshotting increments `snapshot_attempts`, counts entries with any I/O activity, allocates an output array outside the lock, then walks the tree again. Active counters are copied into the snapshot array. If `consume` is true, entries are reset and removed from the tree. Empty snapshots and allocation failures update debug counters.

Dumping directly walks the rb-tree under the spinlock and computes average latencies with `div64_u64()`. Cache init and destroy create and destroy the kmem cache used by rb-tree nodes.

## Dependencies
The file depends on `subvolume_metrics.h` for the public tracker and snapshot types, `super.h` for `CEPH_SUBVOLUME_ID_NONE`, and `mds_client.h` for access to `mdsc->subvol_metrics`. It uses Linux rb-tree, spinlock, atomic64, slab cache, ktime, math64, and seq_file APIs.

## Integration Points
The tracker is embedded in the MDS client. I/O paths call `ceph_subvolume_metrics_record_io()` with inode context and start/end times. Reporting paths call `ceph_subvolume_metrics_snapshot()` to send or consume metrics and `ceph_subvolume_metrics_dump()` for debugfs output. `super.c` initializes and destroys the node cache during Ceph module cache setup.

## Risks
The snapshot path counts entries, drops the lock for allocation, then walks again; concurrent activity can change the count, so the code guards against overflow and returns the entries it copied. Dumping performs `seq_printf()` while holding a spinlock, so large trees would increase lock hold time. Records with zero bytes or nonpositive elapsed time are dropped or normalized, which affects low-latency edge cases. Disabling metrics clears all accumulated but unsent data.

## Test/Build Signals
Build signals include successful Ceph cache initialization linkage from `super.c`. Runtime tests should cover disabled recording, unset subvolume IDs, concurrent first records for the same subvolume, read/write counter updates, consuming and non-consuming snapshots, empty snapshot counters, debugfs dump formatting, and cache destruction after tracker cleanup.
