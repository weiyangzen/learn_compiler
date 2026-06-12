# Research: sources/linux/include/linux/sched/cpufreq.h

## Purpose
Defines the scheduler-to-cpufreq interface used by governors and drivers to react to scheduler utilization updates.

## Important APIs/Data Structures
Defines `SCHED_CPUFREQ_IOWAIT`, `struct update_util_data`, `cpufreq_add_update_util_hook()`, `cpufreq_remove_update_util_hook()`, `cpufreq_this_cpu_can_update()`, `map_util_freq()`, and `map_util_perf()` when `CONFIG_CPU_FREQ` is enabled.

## Control Flow
A cpufreq client registers a per-CPU update hook. Scheduler utilization changes call the registered function with a timestamp and flags such as I/O wait. Mapping helpers convert scheduler utilization to frequency or performance hints.

## Dependencies
Depends on `linux/types.h`, `struct cpufreq_policy`, and `CONFIG_CPU_FREQ`.

## Integration Points
The schedutil governor and cpufreq drivers use this bridge to translate scheduler PELT/utilization data into CPU frequency requests.

## Risks
Hooks are per-CPU and must be registered/unregistered with correct CPU lifetime handling. `map_util_freq()` assumes nonzero capacity and proportional arithmetic; misuse can overflow or divide incorrectly in callers.

## Test/Build Signals
Build with CPU_FREQ on/off. Runtime signals include schedutil frequency transition tests, hotplug hook registration, and I/O wait boost behavior.
