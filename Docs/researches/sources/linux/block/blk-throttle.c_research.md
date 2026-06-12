# Research: sources/linux/block/blk-throttle.c

## Purpose
`blk-throttle.c` implements the block-cgroup throttling policy that enforces per-cgroup bytes-per-second and IOPS limits on a request queue. It is the runtime engine behind hierarchical throttling: it accounts bios, queues throttled work in per-group service queues, schedules redispatch with timers, and exposes cgroup control files for configuring limits and reading stats.

## Important APIs/data structures
- `struct throtl_data`: queue-global throttling state. Holds the top-level `throtl_service_queue`, aggregate queued counts, the owning `request_queue`, and `dispatch_work` used to submit bios that have reached the root.
- `struct throtl_grp`: per-`blkcg_gq` state defined in `blk-throttle.h`; this file allocates, initializes, updates, and frees it through the blkcg policy hooks.
- `throtl_pd_alloc()`, `throtl_pd_init()`, `throtl_pd_online()`, `throtl_pd_offline()`, `throtl_pd_free()`: blkcg policy lifecycle hooks used by `blkcg_policy_throtl`.
- `__blk_throtl_bio()`: main hot-path function called after `blk_should_throtl()` decides a bio should pass through throttling. It either charges and lets the bio continue upward or queues it for later dispatch.
- `blk_throtl_cancel_bios()`: forces all throttled bios for a disk to flush during teardown and `del_gendisk` style shutdown paths.
- `blk_throtl_exit()`: tears down queue-global throttling data after policy deactivation.
- `blk_throtl_init()`: lazily attaches queue throttling state and activates the blkcg policy when the first configuration is written.
- `kthrotld_workqueue`: global workqueue for dispatching root-ready bios.
- Cgroup interfaces:
  - legacy files in `throtl_legacy_files[]`: `throttle.read_bps_device`, `write_bps_device`, `read_iops_device`, `write_iops_device`, and stats files.
  - default hierarchy file in `throtl_files[]`: `max`, parsed as `rbps=`, `wbps=`, `riops=`, `wiops=`.

## Control flow
- Initialization starts when userspace writes a throttling control file. `tg_set_conf*()` / `tg_set_limit()` parse the device and target blkcg via `blkg_conf_*`, call `blk_throtl_init()` if the queue has not yet activated throttling, update carryover state, write new limits into the `throtl_grp`, and call `tg_conf_updated()`.
- `blk_throtl_init()` allocates `throtl_data`, initializes the root service queue and dispatch work, freezes/quiesces the queue, sets `q->td`, and activates `blkcg_policy_throtl`.
- On bio submission, higher-level code calls `blk_throtl_bio()` from the header; once it reaches `__blk_throtl_bio()`, the function walks from the bio’s `throtl_grp` toward the root:
  - If the bio is within current BPS/IOPS limits, it charges accounting and climbs to the parent queue.
  - If it reaches the root without blocking, it marks the bio `BIO_BPS_THROTTLED` and lets normal submission continue.
  - If a limit is exceeded, it enqueues the bio into the current group service queue, updates dispatch time, and arms the parent pending timer.
- Service-queue scheduling is driven by `pending_timer` timers in `struct throtl_service_queue`. `throtl_pending_timer_fn()` runs under `queue_lock`, selects eligible child groups from an RB-tree ordered by `disptime`, dispatches a bounded number of bios upward, and either continues immediately, rearms the timer, or queues root dispatch work.
- Actual issue to the block layer happens in `blk_throtl_dispatch_work_fn()`, which drains bios from the top-level service queue into a local bio list and resubmits them with `submit_bio_noacct_nocheck()` under a plug.
- Slice accounting uses `slice_start`, `slice_end`, `bytes_disp`, and `io_disp`. Helpers such as `tg_dispatch_bps_time()`, `tg_dispatch_iops_time()`, `throtl_trim_slice()`, and `tg_update_carryover()` maintain the “how much already used” model across time and configuration changes.
- Teardown/shutdown paths:
  - `throtl_pd_offline()` calls `tg_flush_bios()` so offline cgroups stop sleeping with queued bios.
  - `blk_throtl_cancel_bios()` walks all descendant blkgs and forces queued bios toward dispatch.
  - `blk_throtl_exit()` deletes the root pending timer, cancels dispatch work, and frees `q->td`.
  - Module init registers the blkcg policy and creates `kthrotld`.

## Dependencies
- Block cgroup core: `blkcg_policy`, `blkcg_activate_policy()`, `blkg_conf_*`, `blkg_rwstat_*`, descendant iteration macros, `blkcg_print_blkgs()`.
- Core block queue internals from `blk.h`: queue freeze/quiesce helpers, `submit_bio_noacct_nocheck()`.
- Bio infrastructure: `bio_list`, bio flags such as `BIO_BPS_THROTTLED`, `BIO_TG_BPS_THROTTLED`, `BIO_CGROUP_ACCT`.
- Kernel scheduling primitives: workqueues, timers, RB trees, spinlocks, RCU.
- Tracing/logging: `blktrace` helpers via `throtl_log()`.

## Integration points
- Called from the generic block submission path through the header-level `blk_throtl_bio()` wrapper.
- Tied into blkcg policy registration as `blkcg_policy_throtl`; other block code treats `q->td` plus `blkcg_policy_enabled()` as the activation signal.
- Configuration arrives through cgroup filesystem files; statistics are exposed through the same mechanism.
- Uses queue-level locking and queue freeze/quiesce protocols, so it is tightly coupled with request-queue lifetime and disk removal paths.
- Root-level dispatch feeds back into normal bio submission rather than directly issuing requests, keeping the rest of the block layer unchanged.

## Risks
- The code depends on careful queue-lock, timer, and RB-tree invariants. Comments around `tg_flush_bios()` document a corruption risk if a non-pending group is forced into redispatch incorrectly.
- Carryover and slice trimming are subtle. Mis-handling negative `bytes_disp` / `io_disp` or stale `slice_end` values can under-throttle or over-throttle after live reconfiguration.
- Hierarchical behavior differs between cgroup v1 and default hierarchy. Root groups on the default hierarchy intentionally bypass limits (`U64_MAX` / `UINT_MAX`), which is easy to misread.
- Cancellation/shutdown is best-effort in the sense that it tries to force queued bios out before queue teardown. Any missed path risks bios stuck behind an inactive timer/work item.
- `bio_issue_as_root_blkg()` bypasses limits for inversion-sensitive bios and relies on later adaptive debt repayment, so instantaneous limit observability is intentionally imperfect.

## Test/build signals
- Build gating: active code requires `CONFIG_BLK_DEV_THROTTLING`; otherwise the header supplies no-op stubs.
- Module init path: `module_init(throtl_init)` allocates `kthrotld` and registers the policy.
- Cgroup file registration in `blkcg_policy_throtl` is a strong integration signal; failures here would surface as missing `throttle.*` or `max` controls.
- Debug/diagnostic signals:
  - `throtl_log()` emits blktrace notes when enabled.
  - Multiple `WARN_ON_ONCE()` checks protect queue-pop invariants and timer tree assumptions.
- Runtime validation points include configuration parsing (`-EINVAL`, `-ERANGE`), lazy activation through `blk_throtl_init()`, and visible stats files for bytes and I/O counts.
