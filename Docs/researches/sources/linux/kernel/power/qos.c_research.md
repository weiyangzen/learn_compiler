# Research: sources/linux/kernel/power/qos.c

## Purpose
`qos.c` implements PM Quality of Service aggregation for latency, wakeup latency, device flags, and frequency constraints. It provides shared priority-list aggregation, notifier dispatch, exported CPU latency and frequency QoS APIs, and misc-device userspace interfaces.

## Important APIs/Data Structures
- `pm_qos_update_target()` adds, updates, or removes `plist_node` requests and recomputes min or max aggregate constraints.
- `pm_qos_update_flags()` maintains aggregate ORed PM QoS flags.
- `struct pm_qos_constraints` stores request lists, target/default/no-constraint values, aggregation type, and optional notifiers.
- CPU latency APIs include `cpu_latency_qos_limit()`, `cpu_latency_qos_add_request()`, `cpu_latency_qos_update_request()`, and `cpu_latency_qos_remove_request()`.
- User interfaces include misc devices `cpu_dma_latency` and optionally `cpu_wakeup_latency`.
- Frequency APIs include `freq_constraints_init()`, `freq_qos_read_value()`, `freq_qos_add_request()`, `freq_qos_update_request()`, `freq_qos_remove_request()`, `freq_qos_add_notifier()`, and `freq_qos_remove_notifier()`.
- `pm_qos_lock` serializes all constraint and flag mutations.

## Control Flow
Generic QoS updates take `pm_qos_lock`, read the previous aggregate, transform `PM_QOS_DEFAULT_VALUE` into the constraint default, mutate the priority list, recompute the target value, drop the lock, trace the update, and notify if the aggregate changed.

CPU latency requests are attached to a global `cpu_latency_constraints` list. Add/update/remove operations validate values, trace operations, call the generic target updater, and wake idle CPUs when the effective latency constraint changes. Opening `/dev/cpu_dma_latency` creates a default request, writes update the request from binary `s32` or textual values, reads return the effective constraint, and release removes the request.

Frequency QoS uses two constraints per `struct freq_constraints`: min frequency aggregates as `PM_QOS_MAX`, and max frequency aggregates as `PM_QOS_MIN`. Request objects carry their type and parent constraint container, so add/update/remove dispatch to the correct list and notify registered listeners.

## Dependencies
- Priority lists, blocking notifier chains, spinlocks, misc devices, uaccess helpers, and tracepoints.
- `CONFIG_CPU_IDLE` gates CPU latency user and kernel APIs.
- `CONFIG_PM_QOS_CPU_SYSTEM_WAKEUP` gates CPU wakeup-latency QoS.
- Frequency users are typically cpufreq/devfreq style drivers that own `struct freq_constraints`.

## Integration Points
- CPU idle governors and platform idle code can read `cpu_latency_qos_limit()` and are poked by `wake_up_all_idle_cpus()` after changes.
- Userspace latency constraints are exposed through `/dev/cpu_dma_latency` and optionally `/dev/cpu_wakeup_latency`.
- Frequency constraint producers and consumers use exported `freq_qos_*` APIs plus notifier chains.
- Device PM QoS code can share `pm_qos_update_flags()` for aggregate flag sets.

## Risks
- Request objects are caller-owned; double add, update-after-remove, or remove of an unknown request triggers warnings and can corrupt caller logic if ignored.
- The global spinlock serializes all QoS classes, so notifier callbacks intentionally run after dropping it.
- Value validation rejects negative values except `PM_QOS_DEFAULT_VALUE`; callers must use the correct sentinel.
- Userspace binary and text writes to misc devices have different parsing paths but both update the same request.

## Test/Build Signals
- Build coverage should include `CONFIG_CPU_IDLE` on/off and `CONFIG_PM_QOS_CPU_SYSTEM_WAKEUP` on/off.
- Runtime tests can open `/dev/cpu_dma_latency`, write latency values, read back aggregate values, and close to remove the request.
- Frequency QoS tests should verify min/max aggregation, no-op update when value is unchanged, notifier delivery on aggregate changes, and cleanup after remove.
- Tracepoints `trace_pm_qos_*` provide runtime visibility.
