# Research: sources/linux/drivers/cpufreq/pasemi-cpufreq.c

## Purpose
This file provides cpufreq support for PA Semi PWRficient systems by switching between hardware-defined A-states exposed through SoC register blocks.

## Important APIs/data structures
- `pas_freqs[]` is a five-state cpufreq table mapping A-state numbers to runtime-discovered frequencies.
- Global MMIO bases `sdcpwr_mapbase` and `sdcasr_mapbase` point at the gizmo/power and A-state request blocks.
- Helper functions `get_astate_freq()`, `get_cur_astate()`, `get_gizmo_latency()`, and `set_astate()` encapsulate the register protocol.

## Control flow
- `pas_cpufreq_init()` first checks machine compatibility and then registers the cpufreq driver.
- `pas_cpufreq_cpu_init()` reads the CPU node's `clock-frequency`, locates the SDC and gizmo nodes in OF, maps their registers, populates the cpufreq table by querying each supported A-state, records the current A-state/frequency, updates `ppc_proc_freq`, and calls `cpufreq_generic_init()`.
- `pas_cpufreq_target()` records the new global `current_astate`, writes that A-state to every online CPU via `set_astate()`, and updates `ppc_proc_freq`.
- `pas_cpufreq_cpu_exit()` only unmaps MMIO during early system states because CPU hotplug is not supported after boot.

## Dependencies
- PowerPC OF address lookup, endian-aware MMIO, SMP/online CPU iteration, and cpufreq core.
- Relies on PA Semi-specific SDC/gizmo register layout and OF compatible strings.

## Integration points
- Integrates with cpufreq as a standard table-based driver named `pas-cpufreq`.
- Exposes helper functions like `restore_astate()` that other platform code can use around low-power paths.

## Risks
- Global MMIO state and the lack of real CPU-hotplug support make lifetime handling fragile.
- The target path writes all online CPUs, so policy/CPU-mask assumptions matter.
- Frequency values are derived from register fields and scaled by `100000`; incorrect interpretation would skew all policy reporting.

## Test/build signals
- OF node discovery for `1682m-sdc`/`pasemi,pwrficient-sdc` and gizmo compatibles is the main probe gate.
- `pr_debug` logging around A-state tables and current state gives good runtime observability.
- Correct update of `ppc_proc_freq` after both init and target transitions is an important integration signal.
