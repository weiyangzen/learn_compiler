# Research: sources/linux/block/blk-wbt.c

## Purpose
`blk-wbt.c` implements writeback throttling (WBT), a request-queue QoS policy that slows buffered writes when read latency exceeds a target. It monitors read completion latency, dynamically scales write queue depth, exposes control knobs, and integrates into the `rq_qos` framework.

## Important APIs/data structures
- `struct rq_wb`: per-queue WBT state. Key members:
  - throttling limits `wb_background`, `wb_normal`
  - mode `enable_state`
  - latency windows `win_nsec`, `cur_win_nsec`
  - latency target `min_lat_nsec`
  - stats callback `cb`
  - read timing hints `sync_issue`, `sync_cookie`, `last_issue`, `last_comp`
  - `rq_wait[]` buckets for background/swap/discard throttling
  - `rq_depth` scaling state
  - embedded `struct rq_qos rqos`
- Public API:
  - `wbt_init_enable_default()`
  - `wbt_enable_default()`
  - `wbt_disable_default()`
  - `wbt_disabled()`
  - `wbt_get_min_lat()`
  - `wbt_set_lat()`
- Internal policy hooks:
  - `wbt_wait()`, `wbt_track()`, `wbt_issue()`, `wbt_requeue()`, `wbt_done()`, `wbt_cleanup()`
  - `wb_timer_fn()` for periodic stats evaluation
  - `wbt_init()` / `wbt_exit()`
- Supporting enums:
  - `enum wbt_flags` for request/bio classification (`TRACKED`, `READ`, `SWAP`, `DISCARD`)
  - WBT state values distinguishing default-vs-manual enable/disable
  - latency evaluation states (`LAT_OK`, `LAT_UNKNOWN`, `LAT_UNKNOWN_WRITES`, `LAT_EXCEEDED`)

## Control flow
- Allocation and enablement:
  - `__wbt_enable_default()` decides whether the queue should auto-enable WBT based on config, queue flags, registration state, and whether a policy already exists.
  - `wbt_init_enable_default()` allocates `rq_wb`, initializes it, attaches it via `rq_qos_add()`, registers the blk-stat callback, and publishes debugfs state.
  - `wbt_enable_default()` only re-enables default state when a policy already exists.
- Request throttling path:
  - `wbt_wait()` is the `rq_qos_ops.throttle` hook. It classifies the bio with `bio_to_wbt_flags()`.
  - Reads are not blocked; they update timestamps.
  - Buffered writes/discards call `__wbt_wait()`, which waits through `rq_qos_wait()` until the relevant inflight counter is below the current limit returned by `get_limit()`.
- Tracking and completion:
  - `wbt_track()` copies bio-derived flags onto the request.
  - `wbt_issue()` snapshots a sync read’s issue time so long-tail latencies can be detected before completion stats arrive.
  - `wbt_done()` and `wbt_cleanup()` decrement inflight counts and wake sleepers when thresholds are crossed.
  - `wbt_requeue()` clears sync-read tracking if the request is requeued.
- Feedback loop:
  - `blk_stat` invokes `wb_timer_fn()` after each active window.
  - `latency_exceeded()` checks sync-read age, sample validity, read minimum latency, write activity, and current inflight counts.
  - Based on the result, `scale_up()` or `scale_down()` adjusts `rq_depth.scale_step`, recalculates `wb_background`/`wb_normal`, wakes waiters, and optionally shortens the monitoring window via `rwb_arm_timer()`.
  - Unknown windows eventually drift the system back toward `scale_step == 0`.
- Runtime reconfiguration:
  - `wbt_set_lat()` freezes the queue, lazily initializes WBT if absent, converts the user value into nanoseconds (`-1` means default), quiesces the queue, updates `min_lat_nsec`, and re-registers debugfs state.
  - `wbt_disable_default()` only turns off policies that are enabled by default, preserving manual settings.
- Teardown:
  - `wbt_exit()` removes the blk-stat callback and frees `rq_wb`.

## Dependencies
- `rq_qos` framework for pluggable queue QoS hooks.
- `blk-stat` for per-window read/write latency statistics.
- Request-depth helpers in `rq_depth`.
- Backing-dev state (`bdi->last_bdp_sleep`) to detect recent dirty-page throttling.
- Queue capabilities from elevator/block core (`blk_queue_write_cache()`, queue depth, rotational hints).
- Tracepoints in `trace/events/wbt.h`.
- Debugfs registration through block debugfs helpers.

## Integration points
- Hooks into the request lifecycle as an `rq_qos` policy, so it runs below generic bio submission but above low-level request dispatch.
- Used by disks through the public helpers declared in `blk-wbt.h`.
- Cooperates with queue registration and debugfs machinery.
- Consumes blk-stat read/write buckets and emits WBT trace events for observability.
- Affects only buffered write-style traffic and discards; sync/direct reads are the protected signal.

## Risks
- The algorithm is heuristic by design. It reacts to minimum read latency and incomplete windows, so misclassification is possible on sparse or bursty workloads.
- The code intentionally allows negative scaling when only writes are active, boosting write throughput until reads reappear. That improves throughput but complicates reasoning about steady-state depth.
- The sync-read “cookie” is only an address comparison hint and must never be dereferenced after completion; the code is careful, but this pattern is fragile.
- Dynamic state changes are split between default/manual enable states. Callers that assume a simple boolean on/off model will mis-handle transitions.

## Test/build signals
- Build gating: active implementation requires `CONFIG_BLK_WBT`; the header supplies stubs otherwise.
- Debugfs signals under `CONFIG_BLK_DEBUG_FS` expose current window, enabled state, inflight counts, target latency, and derived limits.
- Tracepoints:
  - `trace_wbt_lat`
  - `trace_wbt_stat`
  - `trace_wbt_step`
  - `trace_wbt_timer`
- Queue freeze/quiesce in `wbt_set_lat()` and `wbt_init_enable_default()` is a strong integration signal and a likely place for regressions if lifecycle ordering changes.
