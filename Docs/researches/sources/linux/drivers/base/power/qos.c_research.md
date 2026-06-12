# Research: sources/linux/drivers/base/power/qos.c

## Purpose
This file implements per-device PM QoS constraint management. It allocates per-device QoS state on demand, supports kernel and user-owned requests for latency, frequency, and flags, exposes selected constraints to sysfs, and wires change notification into the PM QoS core.

## Important APIs/Data Structures
- Global locks:
  `dev_pm_qos_mtx` for request/state lifetime and `dev_pm_qos_sysfs_mtx` for sysfs exposure sequencing.
- Core state:
  `struct dev_pm_qos *dev->power.qos`, containing resume-latency, latency-tolerance, frequency constraints, flags, and optional user-owned request handles.
- Request APIs:
  `dev_pm_qos_add_request()`, `dev_pm_qos_update_request()`, `dev_pm_qos_remove_request()`, `dev_pm_qos_add_ancestor_request()`.
- Query APIs:
  `dev_pm_qos_flags()`, `dev_pm_qos_read_value()`, `dev_pm_qos_get_user_latency_tolerance()`.
- Notifier APIs:
  `dev_pm_qos_add_notifier()`, `dev_pm_qos_remove_notifier()`.
- User/sysfs-facing helpers:
  `dev_pm_qos_expose_latency_limit()`, `dev_pm_qos_hide_latency_limit()`, `dev_pm_qos_expose_flags()`, `dev_pm_qos_hide_flags()`, `dev_pm_qos_update_flags()`, `dev_pm_qos_update_user_latency_tolerance()`, `dev_pm_qos_expose_latency_tolerance()`, `dev_pm_qos_hide_latency_tolerance()`.
- Lifetime helper:
  `dev_pm_qos_constraints_destroy()`.

## Control Flow
- Lazy allocation:
  `dev_pm_qos_add_request()` takes `dev_pm_qos_mtx`, allocates the per-device QoS container on first use with `dev_pm_qos_constraints_allocate()`, then inserts the request via either `freq_qos_add_request()` or `apply_constraint()`.
- Constraint updates:
  `apply_constraint()` dispatches by request type to PM QoS or frequency QoS backends, and for latency tolerance it also calls `dev->power.set_latency_tolerance()` when the aggregate changes.
- Request mutation:
  `__dev_pm_qos_update_request()` extracts the current value from the active request object and only reapplies the backend update if the value changes.
- Request removal:
  `__dev_pm_qos_remove_request()` removes the backend constraint, then zeroes the request object so reuse checks work correctly.
- Destroy path:
  `dev_pm_qos_constraints_destroy()` removes sysfs exposure, flushes all active request lists, marks `dev->power.qos` as `ERR_PTR(-ENODEV)`, and frees the container.
- User-owned exposure flow:
  the `expose_*` helpers allocate a dedicated request, install it as the user-owned request for that device, then add the corresponding sysfs files; hide helpers remove sysfs first and then drop the stored request.
- Ancestor requests:
  `dev_pm_qos_add_ancestor_request()` climbs the parent chain according to the requested constraint type and applies the request to the first suitable ancestor.

## Dependencies
- Core PM QoS and frequency QoS infrastructure.
- Driver core power state in `struct device::power`.
- Runtime PM is used around flag and latency-tolerance sysfs operations so the target device is not suspended while state changes are applied.
- Sysfs helper functions declared in `power.h`.

## Integration Points
- Device drivers and subsystems use these APIs to express per-device latency, frequency, and flag requirements.
- Sysfs exposure bridges user space into the same request machinery instead of maintaining separate state.
- Latency tolerance integrates with a device-provided `set_latency_tolerance` callback, making this file the policy front-end for device-specific latency programming.
- The request-destroy path is expected to run from the PM/device teardown path under device PM locking.

## Risks
- The subsystem relies on two mutexes plus `dev->power.lock`; lock ordering is deliberate, especially around sysfs exposure and teardown.
- `dev->power.qos` can transition to `ERR_PTR(-ENODEV)` during device removal, so callers racing with teardown must handle `-ENODEV`.
- Some operations require the device not to be runtime-suspended, especially flags-related updates; the file partially enforces this by taking runtime PM references in user-facing helpers.
- Because request objects are caller-owned for kernel APIs, forgetting to preserve or zero them correctly can lead to reuse or lifetime bugs.

## Test/Build Signals
- Runtime signals should cover:
  add/update/remove for each request type, notifier delivery, ancestor lookup, teardown on device removal, and sysfs exposure/hide flows.
- The companion KUnit file exercises frequency QoS aggregation specifically; this file still needs broader tests for latency, flags, user-owned requests, and `-ENODEV` teardown races.
- Tracepoints `trace_dev_pm_qos_*` provide built-in observability for request lifecycle events.
