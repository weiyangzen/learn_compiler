# Research: sources/linux/drivers/cpufreq/vexpress-spc-cpufreq.c

## Purpose
This is a full ARM big.LITTLE CPUFreq driver for Versatile Express SPC systems. It manages per-cluster clocks, merges frequency tables when bL switching is enabled, and coordinates cluster migration and rate updates.

## Important APIs/Data Structures
- `clk[]`, `freq_table[]`, and `cluster_usage[]` hold per-cluster clock/table state plus a synthetic virtual-cluster table.
- `physical_cluster` and `cpu_last_req_freq` are per-CPU state used for bL switcher mode.
- `ve_spc_cpufreq_set_rate()` is the core transition helper: it updates requested per-CPU state, sets new cluster rates, and optionally triggers cluster migration.
- `get_cluster_clk_and_freq_table()` and `merge_cluster_tables()` prepare either a real-cluster table or a merged virtual table.
- `ve_spc_cpufreq_driver` exposes the policy callbacks and energy model registration.

## Control Flow
- Probe initializes cluster locks, discovers whether bL switching is already enabled, adjusts driver flags, registers the CPUFreq driver, and then registers a bL switcher notifier.
- `ve_spc_cpufreq_init()` determines whether the policy maps to a real cluster or a virtual merged domain, acquires OPP/clock data, populates `policy->freq_table`, and sets transition latency.
- `ve_spc_cpufreq_set_target()` chooses a new target frequency and, when bL switching is active, may move a CPU between A7 and A15 clusters depending on the requested rate.
- Remove unregisters both the notifier and the CPUFreq driver.

## Dependencies
- Common clock framework.
- OPP framework for building frequency tables.
- CPU topology helpers.
- Optional `CONFIG_BL_SWITCHER` support from `asm/bL_switcher.h`.

## Integration Points
- Registers a standalone CPUFreq driver with optional cooling-device support when bL switching is not active.
- Coordinates with the bL switcher notifier to tear down and rebuild CPUFreq registration around switching enable/disable events.
- Uses OPP data as the source of per-cluster frequency tables and energy model registration.

## Risks
- The virtual-cluster mode is more complex than standard per-cluster CPUFreq because it mixes migration policy and clock setting.
- The file carries an explicit workaround for `clk_set_rate()` not reliably surfacing hardware/firmware failure.
- Reference counting around shared tables and mixed cluster usage must stay balanced to avoid leaks or stale state.

## Test/Build Signals
- Built as the `vexpress-spc-cpufreq` platform driver.
- Good signals are successful table construction for both clusters, correct merged-table behavior under bL switching, and consistent `get_rate()` results.
- Stress validation should include migration thresholds, notifier-driven re-registration, and error handling when clock rate writes do not stick.
