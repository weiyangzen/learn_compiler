# Research: sources/linux/include/linux/pm_qos.h

## Purpose
Defines Power Management Quality of Service constraints for CPU latency, device resume latency, latency tolerance, frequency limits, and device PM flags.

## Important APIs/data structures
Core types are `struct pm_qos_constraints`, `struct pm_qos_request`, `struct pm_qos_flags`, `struct freq_constraints`, `struct freq_qos_request`, `struct dev_pm_qos_request`, and `struct dev_pm_qos`. APIs include `pm_qos_read_value()`, `pm_qos_update_target()`, flag updates, CPU latency request helpers, CPU wakeup latency, device QoS add/update/remove, notifier management, ancestor requests, sysfs exposure helpers, and frequency QoS helpers.

## Control flow
Requests are added to plist-backed constraints, the effective target is recalculated using min or max semantics, and optional notifiers are invoked. Device PM QoS stores request pointers in `dev->power.qos`, while frequency requests operate on min/max constraint pairs.

## Dependencies
The header depends on priority lists, blocking notifier heads, device core types, frequency defaults, and PM Kconfig guards.

## Integration points
Runtime PM, suspend/resume latency policy, cpuidle, frequency scaling, sysfs PM attributes, and PM domain governors consume these constraints.

## Risks
The comment explicitly requires 32-bit atomic reads for `target_value` and `effective_flags`. Disabled PM/CPU-idle builds provide permissive or no-op stubs, so callers must not treat request activity as universal.

## Test/build signals
Build both `CONFIG_PM` and non-PM paths plus `CONFIG_CPU_IDLE` and `CONFIG_PM_QOS_CPU_SYSTEM_WAKEUP`. Functional tests should add, update, remove, and notify min/max/flag requests.
