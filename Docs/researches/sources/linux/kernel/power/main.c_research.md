# Research: sources/linux/kernel/power/main.c

## Purpose
`main.c` provides core PM subsystem setup and the main `/sys/power` control surface. It creates the power kobject, workqueues, suspend statistics, PM notifier chain, sync helpers, debug controls, wakeup-count handling, and the dispatch path from sysfs state strings to suspend or hibernation.

## Important APIs/Data Structures
- `pm_init()` creates `pm_wq`, `pm_fs_sync_wq`, initializes hibernation sizing and suspend states, creates `power_kobj`, and registers sysfs groups.
- `lock_system_sleep()` and `unlock_system_sleep()` serialize sleep transitions with `system_transition_mutex` and temporarily mark the caller `PF_NOFREEZE`.
- `pm_restrict_gfp_mask()` and `pm_restore_gfp_mask()` suppress `__GFP_IO` and `__GFP_FS` during suspended-device windows.
- `pm_sleep_fs_sync()` queues `ksys_sync_helper()` and aborts if wakeup events appear.
- `register_pm_notifier()`, `unregister_pm_notifier()`, `pm_notifier_call_chain()`, and `pm_notifier_call_chain_robust()` implement PM transition notifications.
- `struct suspend_stats` records success/failure counters, failed devices, errno values, failed steps, and hardware sleep-time metrics.
- Sysfs attributes include `state`, `pm_async`, `mem_sleep`, `sync_on_suspend`, `wakeup_count`, `autosleep`, `wake_lock`, `wake_unlock`, `pm_test`, `pm_print_times`, `pm_wakeup_irq`, `pm_debug_messages`, `pm_trace`, `pm_freeze_timeout`, and `freeze_filesystems`, depending on config.

## Control Flow
Initialization allocates PM workqueues first, then initializes hibernation image defaults and suspend state labels. It creates `/sys/power`, installs the base attribute group and optional `suspend_stats` group, initializes debug timing defaults, and starts autosleep support.

Writing `/sys/power/state` calls `state_store()`. The string is decoded as `disk` first, then suspend labels. Suspend requests route to `pm_suspend()` after mapping `mem` to `mem_sleep_current`; hibernation requests call `hibernate()`. Autosleep is locked around state-changing sysfs writes so manual and automatic transitions do not race.

The wakeup-count attribute follows the non-racy wakeup protocol: read obtains a count with event checking, write saves the previously read count and fails if a wakeup event arrived. PM statistics are updated from device PM and suspend code through `dpm_save_failed_dev()`, `dpm_save_failed_step()`, `dpm_save_errno()`, `pm_report_hw_sleep_time()`, and `pm_report_max_hw_sleep()`.

## Dependencies
- Suspend and hibernation entrypoints from `suspend.c` and `hibernate.c`.
- Wakeup event accounting from the device PM wakeup core.
- Notifier chains, workqueues, kobjects/sysfs, debugfs, and seq_file.
- ACPI FADT low-power S0 flag controls visibility of hardware sleep-time statistics.
- Optional autosleep, wakelock, PM trace, PM sleep debug, freezer, and filesystem-freeze support.

## Integration Points
- `/sys/power/state` is the primary userspace entrypoint for suspend and hibernation.
- `/sys/power/mem_sleep` selects the actual implementation behind `state=mem`.
- `/sys/power/wakeup_count` integrates systemd-style non-racy suspend initiation with the wakeup-source core.
- `/sys/power/suspend_stats/*` and debugfs `suspend_stats` expose transition diagnostics.
- PM clients register notifiers through exported notifier registration APIs.
- `pm_wq` is exported as the common PM workqueue.

## Risks
- `system_transition_mutex` must be held while changing transition-sensitive global state such as `gfp_allowed_mask`.
- Failed sysfs writes must consistently unlock autosleep and system sleep locks.
- Wakeup-count misuse by userspace can still lead to aborted transitions; the kernel path protects against races only when the protocol is followed.
- The suspend statistics ring buffers keep only two recent devices, errno values, and steps, so diagnostics are intentionally lossy.
- Attribute availability varies heavily with config, so userspace must not assume all files exist.

## Test/Build Signals
- `core_initcall(pm_init)` must create `/sys/power` and the enabled attributes without init errors.
- Runtime suspend/hibernate attempts should update `suspend_stats` and emit state entry/exit messages.
- Debugfs `suspend_stats` appears with `CONFIG_DEBUG_FS`.
- Config-sensitive builds should cover `CONFIG_PM_SLEEP`, `CONFIG_SUSPEND`, `CONFIG_HIBERNATION`, `CONFIG_PM_SLEEP_DEBUG`, `CONFIG_PM_AUTOSLEEP`, `CONFIG_PM_WAKELOCKS`, `CONFIG_FREEZER`, and `CONFIG_PM_TRACE`.
