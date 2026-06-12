# Research: sources/linux/net/rds/ib_stats.c

## Purpose
`ib_stats.c` provides per-CPU RDS/IB transport statistics and a snapshot exporter for the generic RDS info interface.

## Important APIs/Data Structures
The file defines `DEFINE_PER_CPU_SHARED_ALIGNED(struct rds_ib_statistics, rds_ib_stats)`, a static `rds_ib_stat_names[]` name table, and `rds_ib_stats_info_copy`. Statistics cover connection events, CQ events, send throttling, receive refill, ACK behavior, MR pool activity, and atomic operation counts.

## Control Flow
`rds_ib_stats_info_copy` first reports the number of available stat entries regardless of buffer size. If the caller-provided `avail` can hold all entries, it iterates over online CPUs, sums each `u64` field into a local aggregate `struct rds_ib_statistics`, and passes names plus values to `rds_stats_info_copy`.

## Dependencies
This file includes `rds.h` and `ib.h`. It depends on the exact field order and width of `struct rds_ib_statistics` matching `rds_ib_stat_names[]`, and on the generic stats copier declared in `rds.h`.

## Integration Points
IB send, receive, and MR code update `rds_ib_stats` through `rds_ib_stats_inc` and related macros defined outside this file. The IB transport exposes `rds_ib_stats_info_copy` through its `struct rds_transport` stats callback, which is reachable via the RDS info getsockopt path.

## Risks
The exporter casts the statistics structure to `uint64_t *`, so all statistic members must remain 64-bit counters and the name array must stay in lockstep with the struct layout. It only sums online CPUs, which matches normal per-CPU stat reporting but can omit counters from offline CPUs.

## Test/Build Signals
Compile-time structure/name mismatches are not directly enforced. Runtime validation should compare reported entry count with userspace expectations and exercise IB send/receive/RDMA paths to confirm counters appear under the advertised names.
