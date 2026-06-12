# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-srv-stats.c

## Purpose

This file implements the server-side RDMA statistics reset and formatting helpers used by RTRS server sysfs stats files. It aggregates per-CPU read/write counters into one sysfs line and supports resetting those counters.

## Important APIs/Data Structures

- `rtrs_srv_reset_rdma_stats(struct rtrs_srv_stats *stats, bool enable)` clears every CPU's `struct rtrs_srv_stats_rdma_stats` when `enable` is true.
- `rtrs_srv_stats_rdma_to_str(struct rtrs_srv_stats *stats, char *page)` sums per-CPU read count, read bytes, write count, and write bytes.
- `struct rtrs_srv_stats` and `struct rtrs_srv_stats_rdma_stats` are declared in `rtrs-srv.h`.
- The printed format is four unsigned 64-bit values: read count, read total size, write count, write total size.

## Control Flow

- Sysfs store handlers generated through `STAT_ATTR` call `rtrs_srv_reset_rdma_stats()` when users write `1` to the `rdma` stats attribute.
- Sysfs show handlers call `rtrs_srv_stats_rdma_to_str()`, which loops over all possible CPUs and accumulates counters into a local `sum`.
- The function emits the summed values with `sysfs_emit()`.

## Dependencies

- Includes `rtrs-srv.h` for stats struct definitions and server declarations.
- Uses kernel per-CPU helpers, `for_each_possible_cpu()`, `per_cpu_ptr()`, `memset()`, and `sysfs_emit()`.
- Relies on update-side accounting from `rtrs_srv_update_rdma_stats()` in `rtrs-srv.h`, which is called in `rtrs-srv.c`.

## Integration Points

- `rtrs-srv-sysfs.c` exposes this file through the `rdma` stats attribute under each server path's `stats` kobject.
- `process_read()` and `process_write()` in `rtrs-srv.c` update the counters that this file reports.
- Documentation ABI referenced in the header comments defines how userspace interprets the four output fields.

## Risks

- Reset only accepts `enable == true`; writing `0` through the generated store path returns `-EINVAL`.
- Aggregation is lockless. It is suitable for approximate live stats, but counters can change while being summed.
- The function iterates possible CPUs rather than online CPUs to include counters from CPUs that may have gone offline.

## Test/Build Signals

- Build signal: server sysfs code links against `rtrs_srv_reset_rdma_stats()` and `rtrs_srv_stats_rdma_to_str()`.
- Runtime signal: reading `stats/rdma` returns four numbers and writing `1` clears future reads to zero until new IO arrives.
- IO signal: read and write requests increase the corresponding count and byte totals.
