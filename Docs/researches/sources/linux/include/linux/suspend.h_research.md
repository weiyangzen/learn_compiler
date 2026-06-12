# Research: sources/linux/include/linux/suspend.h

## Purpose
This header defines kernel interfaces for system suspend, suspend-to-idle, hibernation, PM sleep notifications, wakeup tracking, and suspend debug reporting.

## Important APIs/Data Structures
Core types include `suspend_state_t`, `struct platform_suspend_ops`, `struct platform_s2idle_ops`, `struct pbe`, `struct platform_hibernation_ops`, and `enum suspend_stat_step`. APIs include `suspend_set_ops()`, `pm_suspend()`, `s2idle_set_ops()`, `s2idle_wake()`, `hibernation_set_ops()`, `hibernate()`, `register_pm_notifier()`, `pm_wakeup_pending()`, `lock_system_sleep()`, `pm_restrict_gfp_mask()`, and failure recording helpers.

## Control Flow
Suspend state selection uses `pm_suspend_target_state` and platform callbacks. System suspend runs begin, prepare, late prepare, enter, wake, finish, end, and recovery callbacks depending on failure point. Suspend-to-idle tracks `s2idle_state`. Hibernation adds image creation and restoration callbacks, nosave-page tracking, architecture save/resume hooks, and restore page backup entries. PM sleep notifiers and wakeup counters coordinate with userspace and devices.

## Dependencies
The header depends on `swap.h`, `notifier.h`, `init.h`, `pm.h`, `mm.h`, `freezer.h`, and architecture errno definitions. Many declarations are gated by `CONFIG_SUSPEND`, `CONFIG_HIBERNATION`, `CONFIG_PM_SLEEP`, debug, autosleep, VT, and snapshot-device options.

## Integration Points
It is used by PM core code, platform suspend implementations, architecture suspend/hibernate code, device power management, wakeup-source tracking, and `/sys/power` controls.

## Risks
Callback ordering matters; platform callbacks must tolerate partial failure paths. Stubbed functions return success, false, or `-ENOSYS` depending on configuration, so callers must not assume feature availability. The `sync_on_suspend_enabled` declaration is a bool variable in the enabled path but has a function-like stub in the disabled path, which can catch misuse at compile time.

## Test/Build Signals
Build signals are configuration matrix coverage for suspend, hibernation, PM sleep, and debug disabled/enabled paths. Runtime signals include suspend/resume cycle success, wakeup count behavior, notifier delivery, hibernation image save/restore success, and suspend failure step reporting.
