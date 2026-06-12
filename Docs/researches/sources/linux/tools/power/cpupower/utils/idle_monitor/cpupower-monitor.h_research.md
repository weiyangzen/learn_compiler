# Research: sources/linux/tools/power/cpupower/utils/idle_monitor/cpupower-monitor.h

## Purpose
This header defines the idle monitor plug-in ABI shared by `cpupower-monitor.c` and all monitor implementations.

## Important APIs/Data Structures
`enum power_range_e` classifies counter scope as thread, core, package, or machine. `cstate_t` describes one reported state/counter, including name, description, range, id, and either a percentage callback or raw count callback. `struct cpuidle_monitor` describes a monitor plug-in with name, state array, start/stop/register/unregister callbacks, overflow estimate, and flags for root and per-CPU scheduling. It also declares `cpu_count` and `timespec_diff_us`.

## Control Flow
The header has no runtime flow. At runtime `cpupower-monitor.c` calls each monitor's register/start/stop/count/unregister callbacks through this structure.

## Dependencies
It includes stdarg/time and `idle_monitor/idle_monitors.h`. The inline `bind_cpu` helper depends on sched affinity APIs and process IDs. The overflow macro uses gettext.

## Integration Points
Every idle monitor source in this work item includes this header. `idle_monitors.def` and `idle_monitors.h` provide the monitor list declarations, while this header defines the object layout used in that list.

## Risks
State name length is small and architecture-dependent, so monitor names can be truncated. The API relies on global `cpu_count` rather than passing topology size into callbacks. `bind_cpu` mutates process affinity and is used by interval measurement to wake CPUs or by per-CPU MSR sampling.

## Test/Build Signals
Build compatibility requires all monitors to initialize `struct cpuidle_monitor` consistently. Runtime monitor listing validates name lengths, state counts, ranges, root flags, and callback availability.
