# Research: sources/linux/drivers/cpufreq/s5pv210-cpufreq.c

## Purpose
- Provides cpufreq for Samsung S5PV210/S5PC110 by directly reprogramming PLL, divider, DRAM refresh, and regulator state.
- Handles coordinated CPU, memory-bus, and reboot/suspend frequency transitions.

## Important APIs/Data Structures
- `s5pv210_freq_table[]`: five performance levels from 1 GHz down to 100 MHz.
- `dvs_conf[]`: ARM and internal voltage targets per level.
- Directly mapped clock and DMC register bases (`clk_base`, `dmc_base[]`).
- `s5pv210_target()`, `s5pv210_set_refresh()`, and `s5pv210_cpufreq_reboot_notifier_event()`.

## Control Flow
- The built-in platform probe acquires regulators, maps the clock and DMC controller registers from DT, installs a reboot notifier, and registers the cpufreq driver.
- `s5pv210_cpu_init()` gets the relevant clocks, validates that only CPU0 is used, rejects unsupported memory types, snapshots DRAM refresh state, sets the suspend frequency, and calls `cpufreq_generic_init()`.
- `s5pv210_target()` locks `set_freq_lock`, blocks further access during reboot, computes old/new levels, raises voltages before upward transitions, then updates muxes/dividers/APLL and DRAM refresh counters; downward transitions lower voltages afterward.
- The reboot notifier forces `SLEEP_FREQ` and then flips `no_cpufreq_access` so later requests are rejected.

## Dependencies
- DT nodes for the S5PV210 clock controller and DMC blocks.
- Two named regulators: `vddarm` and `vddint`.
- Direct MMIO access to clock/divider registers and DRAM controller refresh registers.

## Integration Points
- Registers as `"s5pv210"` through a built-in platform driver.
- Uses generic suspend handling for both suspend and resume to reapply the sleep frequency.

## Risks
- This is a direct-register driver with a documented temporary-hack note; it is tightly coupled to old platform internals.
- Correctness depends on coordinated PLL, divider, memory-refresh, and regulator sequencing.
- The file explicitly plans eventual migration to `cpufreq-dt`, so it is legacy maintenance code.

## Test/Build Signals
- `builtin_platform_driver(s5pv210_cpufreq_platdrv)` means the driver is always built-in when enabled.
- Probe failures are logged for missing regulators, DT nodes, or register mappings.
- Runtime protection is visible through `no_cpufreq_access` errors after reboot preparation.
