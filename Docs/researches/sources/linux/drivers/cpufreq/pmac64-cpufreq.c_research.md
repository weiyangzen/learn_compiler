# Research: sources/linux/drivers/cpufreq/pmac64-cpufreq.c

## Purpose
- Implements `cpufreq` support for PowerPC G5-era PowerMac systems that can switch between two operating points.
- Abstracts several firmware-specific mechanisms behind common `g5_switch_volt`, `g5_switch_freq`, and `g5_query_freq` callbacks.

## Important APIs/Data Structures
- `g5_cpu_freqs[]`: two-entry frequency table for high and low modes.
- `struct cpufreq_driver g5_cpufreq_driver`: registers the policy callbacks.
- SMU- and PMF-related state such as `g5_pmode_data`, `g5_fvt_table`, `pfunc_*` handles, and `transition_latency`.
- Firmware helpers like `g5_scom_switch_freq()`, `g5_pfunc_switch_freq()`, `g5_smu_switch_volt()`, and `g5_vdnap_switch_volt()`.

## Control Flow
- `g5_cpufreq_init()` locates CPU0's OF node and dispatches to either `g5_pm72_cpufreq_init()` or `g5_neo2_cpufreq_init()` depending on machine compatibility.
- Platform init code reads device-tree properties, finds SMU partitions or PMF platform functions, wires the callback pointers, computes the two exposed frequencies, forces a sync transition, and registers `g5_cpufreq_driver`.
- Runtime policy init is simple: `g5_cpufreq_cpu_init()` calls `cpufreq_generic_init()`.
- Frequency changes go through `g5_cpufreq_target()`, which delegates to the selected firmware-specific switch routine; current speed is returned from the cached `g5_pmode_cur`.

## Dependencies
- Open Firmware / device-tree accessors from `<linux/of.h>`.
- PowerMac firmware interfaces from `<asm/smu.h>`, `<asm/pmac_pfunc.h>`, and SCOM helpers.
- PowerPC globals such as `ppc_proc_freq`.

## Integration Points
- Registers as the `"powermac"` cpufreq driver.
- Consumes OF properties like `clock-frequency`, `cpu-version`, and `power-mode-data`.
- Integrates with Apple SMU firmware or PMF/i2c platform functions depending on the board family.

## Risks
- The driver only exposes two states even though the firmware data structures can describe richer operating-point data.
- Correctness depends heavily on platform firmware contracts; missing PMF hooks or malformed OF properties cause hard failure.
- Voltage/frequency synchronization uses sleeps, polling, and board-specific assumptions, so timing regressions are possible on untested hardware.

## Test/Build Signals
- `CONFIG_PMAC_SMU` changes which initialization path is compiled in.
- `module_init(g5_cpufreq_init)` and module metadata make this a standalone loadable driver.
- Informational logs print the selected frequency and voltage methods and the computed low/high/current MHz values during registration.
