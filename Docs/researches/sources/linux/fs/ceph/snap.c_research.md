# Research: sources/linux/fs/ceph/snap.c

## Purpose
This file implements the CephFS client-side snapshot realm model. It maintains the in-memory hierarchy of `ceph_snap_realm` objects, rebuilds per-realm `ceph_snap_context` vectors from MDS snap traces, queues cap snapshots for dirty inodes when a new snapshot boundary appears, handles MDS snap notifications, and maintains a snapid-to-anonymous-device map for snapped inode presentation.

## Important APIs/Data Structures
- `struct ceph_snap_realm` is the central realm node: red-black tree key `ino`, parent/child links, inherited snap arrays, current snap array, `cached_context`, and the list of inodes with caps.
- `ceph_get_snap_realm()`, `ceph_put_snap_realm()`, and `ceph_lookup_snap_realm()` manage realm lookup and lifetime under `mdsc->snap_rwsem` plus `snap_empty_lock`.
- `ceph_update_snap_trace()` decodes MDS-provided realm traces and updates topology, snap lists, and cached contexts.
- `ceph_handle_snap()` is the MDS snap message entry point, including split handling.
- `ceph_queue_cap_snap()` and `__ceph_finish_cap_snap()` preserve dirty metadata at a snapshot boundary.
- `ceph_get_snapid_map()`, `ceph_put_snapid_map()`, `ceph_trim_snapid_map()`, and `ceph_cleanup_snapid_map()` manage per-snap anonymous block-device numbers.

## Control Flow
Realm references are normally acquired while holding `snap_rwsem`; the 0-to-1 and 1-to-0 transitions coordinate with `snap_empty_lock` so empty realms can be destroyed immediately or deferred to `__cleanup_empty_realms()`. Realm creation inserts into `mdsc->snap_realms`, while destruction removes rb-tree and child links, drops the parent reference, frees snap arrays, and releases the cached snap context.

Snap traces flow through `ceph_update_snap_trace()`. The function decodes one or more encoded `ceph_mds_snap_realm` records, creates missing realms, adjusts parent pointers, updates sequence numbers and snap arrays, then rebuilds contexts downward from the highest changed realm. `build_snap_context()` merges parent snapshots after `parent_since`, realm-local snapshots, and prior-parent snapshots, sorts them in descending snapid order, swaps `cached_context`, and queues dirty realms. After all contexts are rebuilt, each dirty realm is walked and inodes with caps receive cap-snap processing.

`ceph_handle_snap()` decodes the notification header, takes an MDS stopping blocker, locks `snap_rwsem` for topology changes, optionally handles split inode and child-realm reassignment, delegates trace parsing to `ceph_update_snap_trace()`, releases locks, and flushes queued cap snaps. Corrupt traces fence I/O, attempt monitor blocklisting, warn, and may close MDS sessions.

## Dependencies
The file depends on `super.h` for Ceph inode, cap-snap, and realm structures; `mds_client.h` for MDS client/session state; libceph decode helpers; rb-trees, lists, spinlocks, rwsems, anonymous block-device allocation, and Ceph cap flushing functions from other CephFS files.

## Integration Points
MDS message dispatch calls `ceph_handle_snap()`. Inode cap management calls `ceph_change_snap_realm()` as caps attach or move across realms. Writeback and caps code consumes `__ceph_finish_cap_snap()` and `ceph_flush_snaps()`. Snapshot inode handling uses the snapid map helpers to present stable `dev_t` values for different snap namespaces.

## Risks
Realm lifetime is concurrency-sensitive because references can drop outside `snap_rwsem`; missing the empty-list path can leak or free a realm too early. Snap context rebuilding must happen parent-before-child or inherited snap sets become stale. `ceph_queue_cap_snap()` relies on `i_ceph_lock` and snap context ownership; mistakes can lose dirty xattr, size, or mtime state at a snapshot boundary. Corrupt snap traces deliberately fence I/O, so decode validation failures are operationally severe. Snapid map cleanup warns if references remain during teardown.

## Test/Build Signals
Build coverage requires CephFS, cap, MDS, and snapshot code to compile with the prototypes in `super.h`. Runtime signals include snapshot create/delete/split tests, dirty writeback during snapshot creation, concurrent realm moves, corrupted snaptrace rejection, clean unmount after snap activity, and snapid map trimming after timeout.
