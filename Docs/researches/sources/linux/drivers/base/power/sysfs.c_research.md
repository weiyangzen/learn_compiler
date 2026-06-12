# Research: sources/linux/drivers/base/power/sysfs.c

## Purpose
This file publishes device PM policy and statistics in sysfs under the `power` attribute group. It is the user and admin facing layer for runtime PM control, wakeup enablement, and several PM QoS settings.

## Important APIs/data structures
The file defines `power_group_name` and a collection of `DEVICE_ATTR_*` handlers for `control`, `runtime_status`, `runtime_active_time`, `runtime_suspended_time`, `autosuspend_delay_ms`, wakeup counters and timing fields, PM QoS latency and flags, and optional advanced-debug attributes like `runtime_usage`.

The group assembly points are `pm_attr_group`, `pm_runtime_attr_group`, `pm_wakeup_attr_group`, `pm_qos_resume_latency_attr_group`, `pm_qos_latency_tolerance_attr_group`, and `pm_qos_flags_attr_group`.

Lifecycle helpers are `dpm_sysfs_add()`, `dpm_sysfs_remove()`, `dpm_sysfs_change_owner()`, `wakeup_sysfs_add()`, `wakeup_sysfs_remove()`, and the `pm_qos_sysfs_add_*` and remove counterparts.

## Control flow
Each show/store callback translates between a text sysfs interface and PM core operations. For example, `control_store()` maps `"auto"` to `pm_runtime_allow()` and `"on"` to `pm_runtime_forbid()`, while autosuspend delay writes call `pm_runtime_set_autosuspend_delay()`.

`dpm_sysfs_add()` conditionally creates the base power group, merges runtime PM attributes when callbacks exist, merges wakeup attributes when the device is wake-capable, optionally adds PM QoS groups, and finally asks `pm_wakeup_source_sysfs_add()` to create the separate wakeup-source device if needed. Cleanup follows the reverse order on failure and removal.

## Dependencies
This code depends on the runtime PM core in `runtime.c`, wakeup-source state in `wakeup.c` and `wakeup_stats.c`, PM QoS APIs, generic device/kobject/sysfs helpers, and optional `CONFIG_PM_SLEEP`, `CONFIG_PM_AUTOSLEEP`, and `CONFIG_PM_ADVANCED_DEBUG` feature gates.

## Integration points
The values exposed here mirror internal fields maintained by `dev->power` and `dev->power.wakeup`. Driver core device registration calls into these helpers to populate `power/` entries. Wakeup sysfs changes notify userspace with `KOBJ_CHANGE`, which is relevant for hotplug observers and policy daemons.

## Risks
The file mostly reads shared state under `dev->power.lock`, but the interfaces are only as accurate as the underlying counters and timestamps. There is a likely semantic issue in `wakeup_abort_count_show()`, which currently reports `wakeup_count` rather than a distinct abort counter. Partial group merge failures must unwind cleanly or devices will expose inconsistent PM interfaces.

## Test/build signals
Build coverage is driven by PM config options and sysfs group compilation. Runtime validation is straightforward through `/sys/devices/.../power/*`: verify policy changes affect runtime PM state, wakeup attributes appear and disappear with capability toggles, and PM QoS files round-trip supported text values like `auto`, `any`, and `n/a`.
