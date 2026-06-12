# Research: sources/linux/block/blk-iolatency.c

## Purpose
This file implements the `iolatency` block-cgroup latency controller as an `rq_qos` policy. Its job is to protect cgroups with configured latency targets by measuring bio completion times over rolling windows and throttling peer groups when protected workloads miss those targets.

## Important APIs/Data Structures
The central queue-wide object is `struct blk_iolatency`, which embeds `struct rq_qos`, a timer, an enable counter, and deferred enable/disable work. Per-cgroup state lives in `struct iolatency_grp`, which carries per-CPU latency stats, current-window aggregates, queue-depth throttle state via `struct rq_wait`, latency target fields, and a `child_lat` record describing parent-observed scaling pressure. Important entry points are `blkcg_iolatency_throttle()`, `blkcg_iolatency_done_bio()`, `blk_iolatency_init()`, and the cgroup control handlers `iolatency_set_limit()` / `iolatency_print_limit()`.

## Control Flow
On submission, `blkcg_iolatency_throttle()` walks from the bio’s `blkcg_gq` up the hierarchy, calling `check_scale_change()` and then `__blkcg_iolatency_throttle()` at each configured ancestor. Throttling is either queue-depth based through `rq_qos_wait()` and `max_depth`, or delay based when work is issued as root on behalf of the cgroup. On completion, `blkcg_iolatency_done_bio()` decrements inflight counts, records latency into per-CPU stats, and when the current window expires calls `iolatency_check_latencies()` to decide whether the parent’s `scale_cookie` should move up or down. A timer periodically revisits scaled-down groups so stale throttling state can relax, while `iolatency_set_limit()` and `iolatency_set_min_lat_nsec()` enable or disable the whole mechanism lazily depending on whether any cgroup has a nonzero target.

## Dependencies
The implementation depends on block-cgroup policy plumbing, `rq_qos`, `rq_wait`, and queue freezing. It also uses `blk_rq_stat` for HDD-style mean-latency accounting, `calc_load()` for decay averaging, `blkcg_*delay()` helpers for induced sleep, and queue flags like `QUEUE_FLAG_BIO_ISSUE_TIME`. The code assumes bios carry `bi_blkg` and issue timestamps when the controller is enabled.

## Integration Points
This controller registers as both a blkcg policy and an `rq_qos` instance, so it sits in the main bio submit/complete path and exposes a `latency` cgroup file. It interacts with the rest of the block layer through queue freezing, completion accounting, and debug/stat hooks on `blkg_policy_data`. It also coexists with other `rq_qos` users such as writeback throttling and cost/latency controllers via the shared `rq_qos` framework.

## Risks
The throttling logic is deliberately hierarchical and stateful, which makes correctness sensitive to balanced inflight tracking and queue-freeze transitions when `enabled` flips. `issue_as_root` bios are excluded from latency stats but can accumulate delay debt, so mistakes there could either under-throttle or introduce persistent latency inflation. The parent `scale_cookie` protocol is subtle: races are mitigated with atomic compare/exchange and locks, but misordered updates could leave groups stuck throttled or prematurely unthrottled.

## Test/Build Signals
Build signals are successful registration of `blkcg_policy_iolatency` at module init and resolution of `rq_qos`, blkcg, timer, and per-CPU APIs. Runtime signals include the presence of the `latency` cgroup control file, queue flag toggling when the first target is configured, changing `depth=` / `avg_lat=` statistics in blkcg debug output, and observable throttling relief when protected groups stop missing their targets.
