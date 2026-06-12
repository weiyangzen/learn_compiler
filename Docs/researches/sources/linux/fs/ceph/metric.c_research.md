# Research: sources/linux/fs/ceph/metric.c

## Purpose

`metric.c` collects, updates, encodes, and periodically sends CephFS client metrics to a metric-capable MDS session. Metrics cover cap hits/misses, dentry lease hits/misses, opened files/inodes, pinned caps, read/write/metadata latency and IO sizes, and optional subvolume IO metrics.

## Important APIs/Data Structures

- `ceph_metric_init()` initializes counters, metric accumulators, delayed work, and per-metric locks in `struct ceph_client_metric`.
- `ceph_metric_destroy()` cancels delayed work, destroys percpu counters, and drops the retained metric session.
- `ceph_update_metrics()` updates one `struct ceph_metric` with operation count, size sum/min/max, latency sum/min/max, running average, and squared-difference sum for standard deviation.
- Static encoder helpers calculate subvolume metric payload sizes, clamp 64-bit op counters to 32-bit wire fields, initialize `struct ceph_subvolume_metric_entry_wire`, and encode nested Ceph encoding blocks.
- `ceph_mdsc_send_metrics()` builds and sends one `CEPH_MSG_CLIENT_METRICS` message containing the metric head and metric records.
- `metric_get_session()` selects a currently valid session supporting metric collection and, when subvolume metrics are enabled, subvolume metric support.
- `metric_delayed_work()` is the periodic worker that validates/refreshes the selected session, sends metrics if possible, and reschedules.

## Control Flow

Initialization zeroes atomic totals, initializes percpu counters in failure-unwind order, initializes each metric's spinlock and min/max fields, initializes opened inode counters, clears the selected session, and sets up delayed work.

Metric updates are pushed by callers through inline wrappers in `metric.h`, which call `ceph_update_metrics()`. The update function ignores most negative results except `-ENOENT` and `-ETIMEDOUT`, then locks the metric, increments total, adds size and latency, updates min/max, and updates mean/squared-difference state using an online algorithm.

The delayed worker exits immediately if the MDS client is stopping. If metric sending is globally disabled, it logs the disable reason once and returns without rescheduling. Otherwise it ensures the cached session still has a valid state, drops stale sessions, finds a new eligible one under `mdsc->mutex`, sends metrics when a session is available, rate-limited-warns when none is available, and schedules another run through `metric_schedule_delayed()`.

`ceph_mdsc_send_metrics()` first checks that the selected MDS rank is active in the current MDS map. It optionally snapshots subvolume metrics when local tracking is enabled and the session supports `CEPHFS_FEATURE_SUBVOLUME_METRICS`. It calculates the exact message length, allocates a message, writes fixed metric records sequentially, optionally appends the special subvolume metric record with only a type field plus nested encoded payload, patches the metric count, adjusts front length/header fields, and sends through the session connection. Sent subvolume snapshots are stored as the last sent snapshot under `subvol_metrics_last_mutex`.

Destruction cancels delayed work synchronously, destroys all percpu counters, and releases the cached session reference.

## Dependencies

The file depends on Linux percpu counters, math64 helpers, ratelimited logging, ktime, delayed work, spinlocks, and allocation helpers.

Ceph dependencies include wire encode helpers, message allocation/sending, Ceph timespec encoding, client logging, MDS session state helpers from `mds_client.c`, MDS map state helpers, feature bits from `mds_client.h`, subvolume metric tracker APIs, and metric wire structs from `metric.h`.

## Integration Points

- `ceph_mdsc_init()` initializes `mdsc->metric`, and `ceph_mdsc_destroy()` destroys it.
- `mds_client.c` binds or schedules metric sending when sessions open and expose `CEPHFS_FEATURE_METRIC_COLLECT`.
- Read, write, metadata, and copy-from paths use inline wrappers in `metric.h` to feed latency and size data.
- Subvolume metric tracking lives in `mdsc->subvol_metrics`; this file snapshots it and records last-sent snapshots in fields owned by `struct ceph_mds_client`.
- MDS map state is consulted before sending so metrics are not sent to non-active ranks.

## Risks

- `ceph_mdsc_send_metrics()` reads `struct ceph_metric` fields without taking each metric's lock. This favors low overhead but means sent snapshots can observe non-atomic combinations of totals, sums, and averages on weakly synchronized updates.
- Message length and cursor arithmetic must match every encoded record. The subvolume metrics record intentionally lacks the normal metric header, so future consumers must preserve that wire shape.
- Subvolume op counters are clamped from u64 to u32 for wire compatibility; high-throughput clients can lose exact operation counts in that field.
- The worker stops rescheduling when `disable_send_metrics` is set. Re-enabling metrics requires another scheduling trigger from session binding or another caller.
- Session reference ownership is subtle: `metric_get_session()` stores a referenced session, `metric_delayed_work()` drops stale ones, and destroy drops the final cached reference.
- `ceph_metric_destroy()` destroys counters regardless of partial initialization state; callers rely on `ceph_metric_init()` failure unwinding and only destroying fully initialized metrics.

## Test/Build Signals

- Build coverage should include metric structs and subvolume metric support together with MDS client code.
- Runtime signals include periodic `CEPH_MSG_CLIENT_METRICS` messages after a session opens with metric collection support, no sends to non-active MDS ranks, and rate-limited warnings when no eligible session exists.
- Error-path tests should cover allocation failure, subvolume snapshot failure, subvolume encode range failure, and disabled metrics.
- Functional tests should compare metric counts after read/write/metadata operations and verify subvolume metrics are sent only when both local tracking and session feature support are enabled.
