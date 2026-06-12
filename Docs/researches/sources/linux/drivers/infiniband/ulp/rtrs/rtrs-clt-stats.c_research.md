# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-clt-stats.c

## Purpose

`rtrs-clt-stats.c` implements RTRS client statistics accounting and formatting. It tracks per-CPU RDMA read/write counters, total bytes, failover count, CPU migration counters, reconnect counters, inflight requests for the min-inflight policy, and reset helpers used by sysfs attributes.

## Important APIs/Data Structures

- Exported/update helpers: `rtrs_clt_update_wc_stats()`, `rtrs_clt_inc_failover_cnt()`, `rtrs_clt_update_all_stats()`, and `rtrs_clt_init_stats()`.
- Formatting helpers emit sysfs text for CPU migrations, reconnects, and RDMA totals.
- Reset helpers clear RDMA stats, CPU migration stats, reconnect stats, or all stats.
- Data structures are declared in `rtrs-clt.h`: `struct rtrs_clt_stats`, `struct rtrs_clt_stats_pcpu`, `struct rtrs_clt_con`, `struct rtrs_clt_path`, and `struct rtrs_clt_io_req`.

## Control Flow

Work-completion accounting compares the connection's assigned CPU with the current CPU. If they differ, it increments the current CPU's "migration to" counter and atomically increments the original CPU's "migration from" counter. RDMA request accounting sums user and data lengths, increments the current CPU's read/write operation count and byte total, and increments `inflight` when the request uses `MP_POLICY_MIN_INFLIGHT`.

Sysfs formatting aggregates per-CPU counters into a page buffer. RDMA formatting sums read/write counts and sizes plus failover count, then prints the current atomic inflight value. Reset helpers require `enable == true`; otherwise they reject the write with `-EINVAL`.

Initialization allocates per-CPU stats storage and sets `reconnects.successful_cnt` to `-1`, allowing the first established session to reset the visible reconnect baseline later.

## Dependencies

The file depends on RTRS client structure definitions in `rtrs-clt.h`, per-CPU allocation/access APIs, atomics, sysfs emit helpers, and Linux block direction constants `READ` and `WRITE`.

## Integration Points

- `rtrs-clt-sysfs.c` binds the formatting and reset functions to stat attributes via `STAT_ATTR`.
- The main RTRS client path calls update helpers when completions, IO requests, and failover events occur.
- Multipath policy accounting feeds the min-inflight path selector through the shared `stats->inflight` counter.

## Risks

- `rtrs_clt_update_wc_stats()` uses `raw_smp_processor_id()` and `get_cpu_ptr()`; incorrect preemption assumptions could skew CPU migration counts.
- Resetting per-CPU stats is not synchronized against concurrent updates, so sysfs resets are best-effort and may race with live IO.
- `inflight` is reset by `reset_all`, but this file only increments it; decrement behavior must be elsewhere in the client.
- `successful_cnt = -1` is a sentinel that sysfs consumers need to interpret correctly before first successful connection.

## Test/Build Signals

- Build validates the `STAT_ATTR` consumers in `rtrs-clt-sysfs.c` and per-CPU stats structure layout in `rtrs-clt.h`.
- Runtime checks include sysfs stat reads producing expected field counts, reset writes with `1` clearing counters, and invalid reset writes returning `-EINVAL`.
- IO tests should verify read/write byte totals, failover increments, CPU migration counters under CPU-affinity changes, and inflight behavior for min-inflight policy.
