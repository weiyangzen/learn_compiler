# Research: sources/linux/block/blk-pm.c

## Purpose
Implements request-queue runtime power-management helpers for block drivers that use request-based I/O. It bridges queue state and Linux runtime PM so the block layer can block normal I/O during suspend and reopen the queue cleanly during resume.

## Important APIs/data structures
Exports `blk_pm_runtime_init()`, `blk_pre_runtime_suspend()`, `blk_post_runtime_suspend()`, `blk_pre_runtime_resume()`, and `blk_post_runtime_resume()`. The key queue fields are `q->dev` and `q->rpm_status`, together with queue state manipulated through `blk_set_pm_only()`, `blk_clear_pm_only()`, `blk_freeze_queue_start()`, and `q->q_usage_counter`.

## Control flow
`blk_pm_runtime_init()` associates a `struct device` with the queue and enables autosuspend while forcing the delay to `-1` until a real value is configured. `blk_pre_runtime_suspend()` marks the queue as suspending, sets the PM-only gate, temporarily freezes queue usage accounting into atomic mode, and checks whether outstanding non-PM users remain; if so it restores `RPM_ACTIVE`, marks the device busy, and clears PM-only. `blk_post_runtime_suspend()` finalizes the state as either `RPM_SUSPENDED` or back to `RPM_ACTIVE` on error. Resume is split similarly: `blk_pre_runtime_resume()` marks `RPM_RESUMING`, and `blk_post_runtime_resume()` restores `RPM_ACTIVE`, marks the device busy, requests autosuspend again, and clears PM-only if the queue had been blocked.

## Dependencies
Depends on `linux/pm_runtime.h`, `linux/blkdev.h`, and internal blk-mq freeze helpers from `blk-mq.h`. The implementation assumes request-based drivers and uses queue locking plus per-cpu reference state to serialize against in-flight I/O.

## Integration points
Drivers call these helpers from their runtime suspend/resume callbacks. The fast-path companion checks live in `blk-pm.h`, where request submission can decide whether to trigger resume or mark last busy. This file therefore integrates directly with request queue entry/exit logic, runtime PM core, and any blk-mq driver enabling autosuspend.

## Risks
The main risk is state skew between runtime PM state and queue admission state. The suspend path is careful to avoid a race where new non-PM queue entrants slip in after the suspend decision; changing the ordering around `blk_set_pm_only()`, freeze, or `percpu_ref_switch_to_atomic_sync()` would be dangerous. Drivers that call these helpers outside the documented runtime-PM sequence can leave the queue stuck PM-only or report the wrong `rpm_status`.

## Test/build signals
Build signals are the exported symbols and the `CONFIG_PM`-gated header integration. Runtime confidence comes from suspend/resume cycles where autosuspend blocks ordinary I/O, PM requests can still flow, and queues restart without hanging or leaking busy state. There are no dedicated tests in the file; coverage is through drivers that opt into request-based runtime PM.
