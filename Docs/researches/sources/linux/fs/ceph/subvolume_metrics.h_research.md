# Research: sources/linux/fs/ceph/subvolume_metrics.h

## Purpose
This header declares the public CephFS subvolume metrics interface used to collect, snapshot, dump, and manage per-subvolume I/O counters.

## Important APIs/Data Structures
- `struct ceph_subvol_metric_snapshot` is the reporting record: subvolume ID plus read/write ops, bytes, and total latency microseconds.
- `struct ceph_subvolume_metrics_tracker` stores the protected rb-tree, entry count, enabled flag, debug counters, and cumulative totals.
- `ceph_subvolume_metrics_init()`, `destroy()`, and `enable()` manage tracker lifecycle and collection state.
- `ceph_subvolume_metrics_record()` records a fully prepared metric sample.
- `ceph_subvolume_metrics_snapshot()` materializes active metrics into an array.
- `ceph_subvolume_metrics_dump()` renders metrics to a `seq_file`.
- `ceph_subvolume_metrics_record_io()` is the higher-level inode/MDS-client recording helper.
- `ceph_subvolume_metrics_enabled()` is an inline lockless enabled check using `READ_ONCE()`.

## Control Flow
Users initialize a tracker, enable it after feature negotiation or configuration, record I/O events while enabled, periodically snapshot or dump state, then destroy it during MDS client teardown. The cache lifecycle functions are module-level: `ceph_subvolume_metrics_cache_init()` creates the entry cache before any tracker can allocate nodes, and `ceph_subvolume_metrics_cache_destroy()` removes it during module cleanup.

## Dependencies
The header depends on Linux types, rb-tree, spinlock, ktime, and atomic APIs. It forward-declares `seq_file`, `ceph_mds_client`, and `ceph_inode_info` so most users can include the header without pulling in full CephFS internals.

## Integration Points
The tracker type is embedded in the MDS client state. I/O paths use the record helpers, debugfs uses the dump helper, and metric sending code can snapshot and free arrays. `super.c` owns cache initialization and destruction through the declared init/exit helpers.

## Risks
Callers must not inspect the rb-tree directly without the tracker lock. The inline enabled check is intentionally advisory; `record()` rechecks under lock because disable can race. Snapshot arrays returned through `ceph_subvolume_metrics_snapshot()` must be released with `ceph_subvolume_metrics_free_snapshot()`. The header exposes atomic debug counters, but their interpretation depends on the implementation's skip and failure paths.

## Test/Build Signals
Compilation should verify that all users see the tracker and snapshot definitions without circular includes. Runtime tests should ensure tracker lifecycle, lockless enabled checks, snapshot allocation/free, and debug counters remain consistent under concurrent recording and disabling.
