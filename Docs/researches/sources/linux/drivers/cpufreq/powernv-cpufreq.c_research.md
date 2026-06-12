# Research: sources/linux/drivers/cpufreq/powernv-cpufreq.c

## Purpose
- Implements cpufreq for IBM/OpenPOWER bare-metal (`powernv`) systems by controlling local and global pstate registers exposed by OPAL firmware and POWER CPUs.
- Tracks throttling, OCC events, and ramp-down behavior for global pstates.

## Important APIs/Data Structures
- `powernv_freqs[]`: global cpufreq table derived from firmware-provided pstate metadata.
- `struct global_pstate_info`: per-policy ramp-down history and timer state.
- `struct chip`: per-chip throttle state, counters, and work item.
- `powernv_pstate_info` and `pstate_revmap`: map between firmware pstate IDs and cpufreq table indices.
- `set_pstate()`, `powernv_cpufreq_target_index()`, and `powernv_fast_switch()`.

## Control Flow
- `powernv_cpufreq_init()` first requires the OPAL firmware feature, then parses `/ibm,opal/power-mgt` to build the pstate table and reverse map, initializes per-chip masks/workqueues, optionally enables software boost support, registers the cpufreq driver, and hooks reboot/OCC notifiers.
- `powernv_cpufreq_cpu_init()` expands the policy to all SMT siblings, installs the shared throttle sysfs group, points the policy at `powernv_freqs`, and allocates `global_pstate_info` timers on POWER8.
- `powernv_cpufreq_target_index()` checks for throttling, computes local and possibly delayed global pstate values, then sends an IPI to program `PMCR`.
- OCC notifications and work items update throttle counters, trace events, and policy restoration; reboot notification drives all CPUs back to nominal before restart.

## Dependencies
- OPAL firmware notifications and device-tree power-management properties.
- POWER SPR access for `PMCR`, `PMICR`, and `PMSR`.
- Linux timers, workqueues, sysfs attribute groups, and cpufreq fast-switch support.
- The tracepoint definition from `powernv-trace.h`.

## Integration Points
- Registers as `"powernv-cpufreq"`.
- Exposes extra cpufreq attributes such as `cpuinfo_nominal_freq` and the `throttle_stats/` sysfs group.
- Integrates with OCC messages to keep software-visible throttling state aligned with firmware events.

## Risks
- Behavior depends on correct OPAL firmware/device-tree pstate data and chip topology discovery.
- Global pstate ramp-down uses timers and locking, so regressions can show up as stale throttling or wrong boost persistence.
- Throttle handling mixes synchronous target paths with asynchronous OCC work, which raises race-sensitivity.

## Test/Build Signals
- `module_init(powernv_cpufreq_init)` and `module_exit(powernv_cpufreq_exit)` define a standalone module lifecycle.
- The driver advertises `fast_switch` and conditionally `set_boost`, which are key cpufreq capability signals.
- Runtime logs indicate disabled support, throttle conditions, and registration failures in detail.
