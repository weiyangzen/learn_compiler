# Research: sources/linux/tools/power/cpupower/utils/idle_monitor/cpupower-monitor.c

## Purpose
This file implements `cpupower monitor`, the command that registers idle/power monitor plug-ins, samples them over an interval or child command, and prints tabular residency/count results by CPU or package topology.

## Important APIs/Data Structures
Important globals include `all_monitors`, `monitors`, `avail_monitors`, `cpu_count`, `cpu_top`, `mode`, `interval`, and `wake_cpus`. Public utility functions used by monitors include `timespec_diff_us`, `print_n_spaces`, `fill_string_with_spaces`, plus the command entry `cmd_monitor`. It consumes `struct cpuidle_monitor` and `cstate_t` from `cpupower-monitor.h`.

## Control Flow
`cmdline` parses list/show/all modes, interval, monitor selection, and CPU wake behavior. `cmd_monitor` builds CPU topology, defaults selected CPUs to all, iterates every monitor in `all_monitors`, calls each `do_register`, filters root-only monitors for non-root users, optionally lists monitors, optionally narrows by `-m`, then either forks and measures a child command or sleeps for the interval. It prints a header based on package count, prints each selected CPU/package row, unregisters monitors, and releases topology data.

## Dependencies
It depends on monitor definitions generated through `idle_monitors.def`, helper globals (`run_as_root`, `cpus_chosen`, debug/i18n), bitmask state, topology APIs, POSIX fork/wait/signal/sleep, and CPU affinity binding.

## Integration Points
`cpupower.c` dispatches the `monitor` subcommand here. Hardware monitor modules register through `idle_monitors.def`. The output integrates cpuidle sysfs, MSR-based C-state monitors, AMD PCI counters, mperf, and RAPL energy counters.

## Risks
The getopt string declares `i:` but the switch handles `-i` as if it has an argument; this is correct but the help text is outside this file. `fill_string_with_spaces` allocates without checking. `parse_monitor_param` uses `strtok`, mutating the parameter string. Some recursive calls and monitor callbacks ignore return values, so partial monitor failure can surface as `******` cells rather than command failure.

## Test/Build Signals
Smoke tests include `cpupower monitor -l`, default interval output, `-m Idle_Stats`, invalid monitor names, non-root filtering of root-only monitors, CPU mask filtering, and monitoring a short child command. Hardware-specific tests should verify registered monitor sets on Intel, AMD, and non-x86 systems.
