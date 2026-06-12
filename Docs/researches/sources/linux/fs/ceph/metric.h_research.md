# Research: sources/linux/fs/ceph/metric.h

## Purpose

`metric.h` defines CephFS client metric types, wire record layouts, in-memory metric accumulators, the global metric container, and lightweight update/scheduling APIs used by the MDS client and IO paths.

## Important APIs/Data Structures

- `disable_send_metrics` is an external global flag used by scheduling and worker code to suppress metric sending.
- `enum ceph_metric_type` enumerates wire metric types, including cap info, read/write/metadata latency, dentry lease stats, opened files/inodes, pinned caps, IO sizes, average/stdev metric ids, and subvolume metrics.
- `CEPHFS_METRIC_SPEC_CLIENT_SUPPORTED` is the feature-spec list advertised to the MDS during session open. It must end with the highest metric bit value.
- Packed wire structs include `ceph_metric_header`, `ceph_metric_cap`, latency records, dentry lease records, opened file/inode records, pinned cap records, read/write IO size records, `ceph_subvolume_metric_entry_wire`, legacy internal `ceph_subvolume_metric_entry`, and `ceph_metric_head`.
- `enum metric_type` indexes in-memory metric buckets: read, write, metadata, copyfrom.
- `struct ceph_metric` stores lock-protected totals, size min/max/sum, latency sum/average/squared sum/min/max.
- `struct ceph_client_metric` stores global atomic/percpu counters, the per-operation metric array, opened file/inode counters, cached MDS session, and delayed work.
- Inline helpers schedule delayed work, increment cap hit/miss counters, and route read/write/metadata/copyfrom updates to `ceph_update_metrics()`.

## Control Flow

Callers increment simple counters directly through atomics/percpu counters or wrappers such as `ceph_update_cap_hit()` and `ceph_update_cap_mis()`. Operation paths call `ceph_update_read_metrics()`, `ceph_update_write_metrics()`, `ceph_update_metadata_metrics()`, or `ceph_update_copyfrom_metrics()` with start/end ktime, size, and return code.

`metric_schedule_delayed()` skips scheduling when metrics are disabled; otherwise it schedules the delayed worker roughly once per second. `metric.c` owns the worker body and the wire encoder.

The wire structs are laid out to be copied directly into message buffers. Each normal metric record starts with `struct ceph_metric_header`, whose `type`, version, compatibility, and data length identify the following payload. Subvolume metrics use their own nested encoded form documented in `metric.c`.

## Dependencies

The header depends on Ceph core types for `struct ceph_timespec`, Linux percpu counters, ktime, atomics, spinlocks, and delayed work declarations through included or transitive kernel headers. It forward-references `struct ceph_mds_session` by storing a pointer in `struct ceph_client_metric` via included MDS client context.

## Integration Points

- `mds_client.h` embeds `struct ceph_client_metric` inside `struct ceph_mds_client`.
- `metric.c` implements initialization, destruction, sending, and accumulator update logic for this header's declarations.
- `mds_client.c` advertises metric spec bits during session open, binds metric sessions, schedules delayed sends, and updates metadata latency after replies.
- IO paths outside this subset can update read/write/copyfrom metrics through the inline wrappers.
- MDS server-side code must agree with the packed wire layouts, especially `ceph_subvolume_metric_entry_wire`.

## Risks

- Packed wire layout changes are protocol changes. Field order, endianness, version, compat, and `data_len` must remain aligned with MDS expectations.
- `CEPHFS_METRIC_SPEC_CLIENT_SUPPORTED` includes `CLIENT_METRIC_TYPE_MAX` as a final element so byte-size calculation can see the highest bit. Removing or reordering this convention can corrupt advertised metric capabilities.
- In-memory `struct ceph_metric` fields are protected by a spinlock for updates, but readers in the sender may not lock every field; consumers should treat sent metrics as approximate snapshots.
- `metric_schedule_delayed()` silently does nothing when disabled, so code expecting periodic sends after re-enable needs an explicit scheduling event.
- The old `ceph_subvolume_metric_entry` is marked internal and not used on wire; using it for wire output would send 64-bit op counts where the MDS expects clamped 32-bit op fields.

## Test/Build Signals

- Compile coverage should verify packed structs and enum constants match the encoder in `metric.c`.
- Protocol tests should confirm metric spec advertisement includes all supported bits and that MDS accepts messages containing fixed records plus optional subvolume metrics.
- Functional tests should cover counter updates, delayed scheduling suppression by `disable_send_metrics`, and min/max/average latency updates across success and tolerated negative return codes.
