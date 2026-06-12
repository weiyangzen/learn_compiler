# Research: sources/linux/fs/ceph/debugfs.c

## Purpose
This file exposes CephFS client state through debugfs when `CONFIG_DEBUG_FS` is enabled. It publishes MDS map/session state, in-flight MDS requests, capability ownership and waiters, client status, writeback congestion tuning, aggregate operation metrics, negotiated metric feature bits, and subvolume metric snapshots. When debugfs is disabled, the exported init and cleanup entry points become no-op stubs.

## Important APIs/Data Structures
The public entry points are `ceph_fs_debugfs_init()` and `ceph_fs_debugfs_cleanup()`, which create and remove the CephFS debugfs files stored in `struct ceph_fs_client`. The seq-file show handlers include `mdsmap_show()`, `mdsc_show()`, `caps_show()`, `mds_sessions_show()`, `status_show()`, `metrics_file_show()`, `metrics_latency_show()`, `metrics_size_show()`, `metrics_caps_show()`, `metric_features_show()`, and `subvolume_metrics_show()`.

Important structures are `struct ceph_fs_client`, `struct ceph_mds_client`, `struct ceph_mdsmap`, `struct ceph_mds_request`, `struct ceph_client_metric`, `struct ceph_metric`, `struct ceph_mds_session`, `struct cap_wait`, and `struct ceph_subvol_metric_snapshot`. The local `struct ceph_session_feature_desc` table maps CephFS session feature bits such as `CEPHFS_FEATURE_METRIC_COLLECT` and `CEPHFS_FEATURE_SUBVOLUME_METRICS` to debugfs-visible names.

Metric formatting is centralized in `CEPH_LAT_METRIC_SHOW` and `CEPH_SZ_METRIC_SHOW`. `congestion_kb_fops` is a writable debugfs simple attribute backed by `fsc->mount_options->congestion_kb`.

## Control Flow
Initialization creates `writeback_congestion_kb`, a `bdi` symlink, top-level read-only files for `mdsmap`, `mds_sessions`, `mdsc`, `caps`, and `status`, then creates a `metrics` directory containing `file`, `latency`, `size`, `caps`, `metric_features`, and `subvolumes`. Cleanup removes each file and recursively removes the metrics directory.

Seq-file reads are mostly snapshot-style. `mdsmap_show()` prints the current MDS map if present. `mdsc_show()` walks `mdsc->request_tree` under `mdsc->mutex` and prints request id, target MDS/session availability, operation name, unsafe status, and inode/dentry/path information. Capability reporting first prints reservation counts, then iterates sessions and each session's caps, and finally prints cap waiters from `mdsc->cap_wait_list`.

Metric handlers copy counters under the relevant synchronization, format totals and latencies, and skip metadata size accounting because metadata operations do not use the size metric. `subvolume_metrics_show()` duplicates the last-sent snapshot under `subvol_metrics_last_mutex`, releases the lock, prints the copy plus send counters, then dumps pending metrics. `metric_features_show()` samples the current metric session feature word under `mdsc->mutex` and derives whether regular and subvolume metrics are effectively enabled.

## Dependencies
The file depends on Linux debugfs, seq_file, atomic/percpu counters, spinlocks, mutexes, math helpers, and the Ceph client libraries for address printing, feature bits, authentication identity, MDS operation names, state names, and decode types. It includes local CephFS headers for `super.h`, `mds_client.h`, `metric.h`, and `subvolume_metrics.h`.

## Integration Points
The init/cleanup functions are called by CephFS mount/client lifecycle code through `struct ceph_fs_client`. The output consumes state maintained by MDS client request submission, capability management, session negotiation, metric collection, and subvolume metrics code. The `metric_features` file is an operator-facing bridge between negotiated MDS features and the runtime `disable_send_metrics` gate. `writeback_congestion_kb` integrates debugfs with mount option tuning.

## Risks
The handlers read live kernel state, so they must hold the right locks while traversing requests, sessions, caps, waiters, and metric snapshots. Path rendering in `mdsc_show()` can fail, and the code intentionally falls back to an empty path string. `subvolume_metrics_show()` handles allocation failure by printing no snapshot rather than holding the mutex during output. Feature checks rely on copying a session feature word while the session remains valid under `mdsc->mutex`; later changes can make the displayed state a point-in-time view only.

Writable `writeback_congestion_kb` accepts a `u64` and casts to `int`, so extreme values depend on debugfs callers behaving sensibly. All debugfs files disappear entirely when `CONFIG_DEBUG_FS` is off, so operational tooling must tolerate their absence.

## Test/Build Signals
Build signals are controlled by `CONFIG_DEBUG_FS`: with it enabled, the file must compile against debugfs and seq_file APIs; without it, only the no-op init/cleanup stubs remain. Runtime signals include the expected debugfs entries under the Ceph client debugfs directory, readable MDS and capability reports during active sessions, metric totals changing after read/write/metadata/copyfrom operations, subvolume snapshots appearing after metric sends, and cleanup removing files on unmount without use-after-free warnings.
