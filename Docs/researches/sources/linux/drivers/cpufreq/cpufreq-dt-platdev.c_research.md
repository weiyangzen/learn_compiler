# Research: sources/linux/drivers/cpufreq/cpufreq-dt-platdev.c

## Purpose
`cpufreq-dt-platdev.c` is an auto-instantiation helper for the generic `cpufreq-dt` driver. It decides, based on machine compatibility and CPU OPP bindings, whether a `cpufreq-dt` platform device should be created automatically at boot.

## Important APIs/data structures
- `allowlist[]`: machines that should always create `cpufreq-dt`, mainly older `operating-points` users.
- `blocklist[]`: machines that should not auto-create `cpufreq-dt`, usually because they have dedicated cpufreq drivers or special wrappers.
- `cpu0_node_has_opp_v2_prop()`: tests whether CPU0 has `operating-points-v2`.
- `cpufreq_dt_platdev_init()`: initcall entry point.

## Control flow
- `cpufreq_dt_platdev_init()` runs at `core_initcall()` time.
- It first checks the machine against `allowlist`; if matched, it may also pass `struct cpufreq_dt_platform_data` from the table entry.
- If not allowlisted, it checks whether CPU0 uses `operating-points-v2`; if so and the machine is not blocklisted, it creates the `cpufreq-dt` platform device.
- If neither condition is met, it returns `-ENODEV` and does nothing.

## Dependencies
- OF machine matching, CPU device-tree lookup, and the local `cpufreq-dt.h` platform-data struct.
- Depends on the generic `cpufreq-dt` platform driver to consume the generated device.

## Integration points
- The sole integration point is `platform_device_register_data(NULL, "cpufreq-dt", ...)`.
- The allow/block lists coordinate ownership with SoC-specific drivers such as Airoha and Apple wrappers.

## Risks
- The allowlist/blocklist must be maintained carefully; stale entries can lead to double-registration or to no cpufreq driver loading at all.
- The detection heuristic only inspects CPU0’s DT node for `operating-points-v2`.

## Test/build signals
- `core_initcall()` indicates this file participates very early in boot-device creation.
- Successful behavior is visible indirectly: a `cpufreq-dt` platform device exists only when the policy rules here allow it.
