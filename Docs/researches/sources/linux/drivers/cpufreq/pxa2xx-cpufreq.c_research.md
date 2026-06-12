# Research: sources/linux/drivers/cpufreq/pxa2xx-cpufreq.c

## Purpose
- Supplies cpufreq support for Intel/Marvell PXA25x and PXA27x processors using board clocks and optional core-voltage scaling.
- Builds different frequency tables for run, turbo, and PXA27x operating ranges.

## Important APIs/Data Structures
- `struct pxa_freqs`: frequency plus min/max voltage constraints.
- `pxa255_run_freqs[]`, `pxa255_turbo_freqs[]`, and `pxa27x_freqs[]`.
- `struct pxa_cpufreq_data` holding the core clock.
- `find_freq_tables()`, `pxa_cpufreq_change_voltage()`, and `pxa_set_target()`.

## Control Flow
- `pxa_cpu_init()` grabs the `"core"` clock and registers the driver only on PXA25x/PXA27x CPUs.
- `pxa_cpufreq_init()` optionally guesses the PXA27x max frequency, acquires the regulator, builds the cpufreq tables, caps PXA27x entries by `pxa27x_maxfreq`, and binds the chosen table to the policy.
- `pxa_set_target()` chooses the active table, raises voltage before upward transitions, changes the clock rate, and lowers voltage after downward transitions.
- The driver uses `pxa_cpufreq_get()` to report the current core clock.

## Dependencies
- PXA CPU identification helpers.
- The common clock framework.
- Optional regulator support via `CONFIG_REGULATOR`.

## Integration Points
- Registers as `"PXA2xx"`.
- Accepts module parameters `pxa27x_maxfreq` and `pxa255_turbo_table`.
- Relies on platform clock naming (`"core"`) and optional `vcc_core` regulator naming.

## Risks
- The file explicitly notes that bus/memory timing updates are platform-specific and not handled here.
- Downward voltage changes ignore failures to avoid a deadlock/bug path, so power savings can silently degrade.
- Frequency tables are partly hard-coded and depend on CPU-family assumptions.

## Test/Build Signals
- `CPUFREQ_NEED_INITIAL_FREQ_CHECK` asks the core to validate the startup rate.
- Runtime logs indicate whether a regulator was found and which table is active.
- `module_init(pxa_cpu_init)` and `module_exit(pxa_cpu_exit)` make the driver loadable.
