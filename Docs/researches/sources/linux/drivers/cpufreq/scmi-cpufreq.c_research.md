# Research: sources/linux/drivers/cpufreq/scmi-cpufreq.c

## Purpose
- Implements cpufreq over the ARM SCMI Performance protocol, using firmware-managed OPP discovery and optional fast channels.
- Connects SCMI performance limits to Linux frequency QoS and the energy model.

## Important APIs/Data Structures
- `struct scmi_data`: policy-private state with domain ID, OPP-sharing cpumask, notifier, and QoS request.
- Global `ph` and `perf_ops` handles for the SCMI performance protocol.
- `scmi_cpufreq_init()`, `scmi_cpufreq_set_target()`, `scmi_cpufreq_fast_switch()`, and `scmi_limit_notify_cb()`.

## Control Flow
- `scmi_cpufreq_probe()` first verifies that the SCMI device is actually referenced by CPU nodes, fetches the performance protocol ops, optionally registers a dummy clock provider, and registers the cpufreq driver.
- Per-policy init resolves the SCMI domain from either `clocks` or `power-domains`, finds CPUs sharing that domain, creates dynamic OPPs through `perf_ops->device_opps_add()` when needed, initializes a cpufreq table from OPPs, enables DVFS-from-any-CPU, and registers a QoS constraint plus a firmware event notifier for performance-limit changes.
- Runtime target requests call `perf_ops->freq_set()` in synchronous or fast-channel mode; current rate comes from `perf_ops->freq_get()`.
- Exit unregisters the SCMI event notifier, removes the QoS request, and tears down dynamic OPP/cpufreq table state.

## Dependencies
- SCMI core and the SCMI Performance protocol.
- OPP framework, energy model, and frequency QoS.
- Device tree for CPU-to-domain association.

## Integration Points
- Registers as `"scmi"` and exposes `set_boost`.
- Uses `cpufreq_register_em_with_opp`-style behavior through a custom EM callback.
- Updates cpufreq policy constraints when SCMI firmware changes max-performance limits.

## Risks
- Firmware is authoritative; if SCMI reports inconsistent OPPs or limits, Linux policy state follows that data.
- Multiple sharing concepts exist here: SCMI performance-domain sharing and OPP-table sharing, and they may differ.
- Dynamic OPP removal in `exit()` assumes the driver owns the OPPs it added for that CPU device.

## Test/Build Signals
- The file advertises governor-per-policy, initial frequency check, cooling support, fast switch, and boost.
- It logs notifier-registration issues without failing policy init, indicating degraded-but-usable behavior is allowed.
