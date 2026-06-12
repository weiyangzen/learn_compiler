# Research: sources/linux/drivers/cpufreq/spear-cpufreq.c

## Purpose
- Implements cpufreq for ST SPEAr platforms using a DT-provided frequency table and clock framework operations.
- Handles the special SPEAr1340 case where different target frequencies require different source parents.

## Important APIs/Data Structures
- Global `spear_cpufreq` bundle with the CPU clock, transition latency, and generated frequency table.
- `spear1340_cpu_get_possible_parent()`, `spear1340_set_cpu_rate()`, and `spear_cpufreq_target()`.

## Control Flow
- Platform probe reads `clock-latency` and a `cpufreq_tbl` array from CPU0's DT node, allocates the cpufreq table, gets `"cpu_clk"`, and registers the driver.
- Policy init attaches the cached clock and frequency table via `cpufreq_generic_init()`.
- Runtime target selection either works directly on `cpu_clk` or, for SPEAr1340, chooses a suitable parent source, rounds the source rate, sets the source clock, and switches the system clock parent.

## Dependencies
- CPU DT node properties `clock-latency` and `cpufreq_tbl`.
- Common clock framework parent/rate manipulation.
- Machine compatibility checks for `"st,spear1340"`.

## Integration Points
- Registers as `"cpufreq-spear"` behind a simple platform driver wrapper.
- Uses generic cpufreq verification and `cpufreq_generic_get`.

## Risks
- The driver assumes DT encodes the entire supported-frequency set correctly.
- SPEAr1340 transitions are more complex because they operate on a source clock that may not be the current ancestor, so parent/rate ordering is critical.
- There is no explicit `.remove` path to free the allocated frequency table or drop the clock in this file.

## Test/Build Signals
- `CPUFREQ_NEED_INITIAL_FREQ_CHECK` is set.
- Probe emits explicit errors for missing CPU DT nodes, invalid `cpufreq_tbl`, missing clocks, or registration failure.
