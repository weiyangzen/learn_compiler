# Research: sources/linux/drivers/powercap/dtpm_devfreq.c

## Purpose
This DTPM backend registers devfreq devices as powercap leaf nodes using the energy model and enforces power caps with device PM QoS max-frequency requests.

## Important APIs and Data Structures
- `struct dtpm_devfreq` wraps a DTPM node, `dev_pm_qos_request`, and `struct devfreq *`.
- `dtpm_ops` implements power-limit setting, current power estimation, power range update, and release.
- `_normalize_load()` converts devfreq busy/total time into a 0..1024 scaled busy fraction.

## Control Flow
Setup finds a devfreq device by DT node, ensures an energy model exists or tries to register one from OPP data, allocates and registers a DTPM leaf named after the parent device, adds a max-frequency PM QoS request, then updates power. Setting a limit selects the highest EM performance state not exceeding the requested power, updates PM QoS, and returns the enforced power. Current power reads the last devfreq status under lock, normalizes load, picks the EM state at or above current frequency, and scales power by busy fraction. Release removes the QoS request and frees state.

## Dependencies
The backend depends on devfreq, device PM QoS, energy model, OPP-to-EM registration, OF lookup, units conversion, and DTPM core exports.

## Integration Points
`dtpm_devfreq_ops` is included by the DTPM subsystem table when `CONFIG_DTPM_DEVFREQ` is enabled. `dtpm.c` calls its setup for DT hierarchy leaves; limits become `DEV_PM_QOS_MAX_FREQUENCY` constraints on the devfreq parent device.

## Risks
Like the CPU backend, `set_pd_power_limit()` indexes `table[i - 1]` and depends on DTPM core clamping to avoid below-min requests. If `devfreq_get_devfreq_by_node()` fails, setup silently returns success and creates no node. Power estimation depends on freshness and correctness of `last_status`.

## Test and Build Signals
Build requires DTPM, energy model, devfreq, OPP, and PM QoS support. Runtime tests should cover devfreq node discovery, OPP energy-model registration fallback, QoS request creation/removal, power-limit writes, load-scaled power reads, and missing devfreq behavior.
