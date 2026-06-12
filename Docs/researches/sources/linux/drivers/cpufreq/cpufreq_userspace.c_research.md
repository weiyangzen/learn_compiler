# Research: sources/linux/drivers/cpufreq/cpufreq_userspace.c

## Purpose
This file implements the `userspace` governor, which lets userspace set an explicit target frequency through the `scaling_setspeed` sysfs interface instead of using an in-kernel load heuristic.

## Important APIs/Data Structures
- `struct userspace_policy` stores `is_managed`, the last requested `setspeed`, and a mutex protecting those fields.
- `cpufreq_gov_userspace` is the governor object, supplying `init`, `exit`, `start`, `stop`, `limits`, `store_setspeed`, and `show_setspeed` callbacks.
- `cpufreq_set()` is the central setter path used by sysfs writes to `scaling_setspeed`.

## Control Flow
- `cpufreq_userspace_policy_init()` allocates the private state and attaches it to `policy->governor_data`.
- `cpufreq_userspace_policy_start()` marks the governor as managing the policy and seeds `setspeed` from `policy->cur`.
- When userspace writes a target, the cpufreq core calls `cpufreq_set()`, which checks `is_managed`, stores the requested frequency, and invokes `__cpufreq_driver_target(policy, freq, CPUFREQ_RELATION_L)`.
- `cpufreq_userspace_policy_limits()` runs whenever min/max limits change; it clamps the stored `setspeed` against the new bounds and reapplies the best legal value.
- `cpufreq_userspace_policy_stop()` clears management state, and `cpufreq_userspace_policy_exit()` frees the private struct.

## Dependencies
- Depends on the cpufreq core's governor callback interface and on `__cpufreq_driver_target()` for actual transitions.
- Uses a local mutex to serialize userspace requests versus governor stop/limit updates.

## Integration Points
- Selected through `scaling_governor=userspace` and controlled through the cpufreq core's `scaling_setspeed` sysfs file.
- Still participates in the standard cpufreq core path, so transitions trigger notifier chains, tracing, stats, and driver-level policy enforcement.

## Risks
- The governor only honors `scaling_setspeed` while `is_managed` is true; writes during startup/teardown are rejected with `-EINVAL`, which is correct but easy for tests to mis-handle.
- `CPUFREQ_RELATION_L` means the core/driver may choose a not-lower legal frequency rather than the exact requested value, so userspace must not assume exact hardware rates.
- Limit changes can silently move the effective target away from the last requested `setspeed`; that is deliberate behavior in `cpufreq_userspace_policy_limits()`.

## Test/Build Signals
- Build signal is straightforward linkage against the cpufreq governor API.
- Runtime signals include the `scaling_setspeed` interface becoming available only under the userspace governor and current frequency tracking the requested/clamped value.
- Useful regressions include governor switching while requests are in flight, min/max QoS changes, and attempts to write `scaling_setspeed` before `start` or after `stop`.
