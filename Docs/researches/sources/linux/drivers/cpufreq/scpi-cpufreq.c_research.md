# Research: sources/linux/drivers/cpufreq/scpi-cpufreq.c

## Purpose
- Provides cpufreq support through the older ARM SCPI firmware interface.
- Builds runtime OPP/cpufreq state from SCPI-provided domain information and device clocks.

## Important APIs/Data Structures
- `struct scpi_data`: policy-private clock and CPU-device handles.
- Global `scpi_ops` interface obtained from the SCPI core.
- `scpi_cpufreq_init()`, `scpi_get_sharing_cpus()`, and `scpi_cpufreq_set_target()`.

## Control Flow
- Platform probe retrieves `scpi_ops` and registers the cpufreq driver.
- Per-policy init gets the CPU device, asks SCPI to add OPPs, derives the cpumask of CPUs in the same SCPI domain, marks OPPs as shared, initializes the cpufreq table from OPPs, acquires the CPU clock, and sets policy latency and DVFS-from-any-CPU capability.
- Runtime transitions use `clk_set_rate()` to drive the frequency and verify that the read-back rate matches the target.
- Exit drops the clock, frees the cpufreq table, removes dynamic OPPs, and frees the policy-private state.

## Dependencies
- SCPI protocol support.
- OPP framework and common clock framework.
- CPU-device/domain discovery through SCPI callbacks.

## Integration Points
- Registers as `"scpi-cpufreq"`.
- Uses `cpufreq_register_em_with_opp` for energy-model integration.
- Wraps a platform driver rather than a dedicated bus-specific core like SCMI.

## Risks
- The protocol is older and less feature-rich than SCMI: there is no fast-switch path and the runtime target relies on clock read-back verification.
- OPP readiness can defer probe, and every init path removes dynamic OPPs on failure, so ownership needs to remain clear.

## Test/Build Signals
- Sets governor-per-policy, initial frequency check, and cooling flags.
- Logs and returns `-EPROBE_DEFER` if OPP setup is not ready yet.
