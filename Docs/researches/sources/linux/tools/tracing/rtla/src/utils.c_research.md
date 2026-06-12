# Research: sources/linux/tools/tracing/rtla/src/utils.c

## Purpose
`utils.c` provides RTLA-wide utility functions for logging, parsing, scheduling, CPU masks, cgroups, CPU latency tuning, idle-state management, optional arguments, and fatal allocation wrappers.

## Important APIs/Data Structures
Exports include `err_msg()`, `debug_msg()`, `fatal()`, `get_llong_from_str()`, `parse_cpu_set()`, `parse_seconds_duration()`, `parse_ns_duration()`, `parse_prio()`, `__set_sched_attr()`, `set_comm_sched_attr()`, `set_pid_cgroup()`, `set_comm_cgroup()`, `set_cpu_dma_latency()`, `auto_house_keeping()`, `parse_optional_arg()`, `strtoi()`, and allocation helpers. With libcpupower, it also saves/restores/disables CPU idle states.

## Control Flow
Parsing helpers convert CLI strings into numeric values, CPU sets, stack formats, and scheduler attributes. Scheduler helpers scan `/proc`, match comm prefixes, and apply `sched_setattr`. Cgroup helpers find the cgroup v2 mount and write PIDs to `cgroup.procs`. Idle helpers snapshot cpuidle disable flags and restore them after limiting deepest states.

## Dependencies
The file depends on POSIX libc, `/proc`, `/dev/cpu_dma_latency`, cgroup v2 files, Linux scheduler syscalls, optional libcpupower `cpuidle.h`, and RTLA globals such as `nr_cpus`.

## Integration Points
Timerlat/osnoise command parsers and runtime setup call these helpers for CPU selection, realtime/deadline priority, workload cgroups, housekeeping affinity, idle latency mitigation, and robust memory allocation.

## Risks
Many helpers return mixed conventions: some return zero on success, cgroup helpers return one on success, and fatal allocation exits. `parse_seconds_duration()` does not reject unknown suffixes. `/proc` scans race with process exit. Idle-state restore depends on a successful prior save.

## Test/Build Signals
`tests/unit/unit_tests.c` covers `strtoi()`, `parse_cpu_set()`, and `parse_prio()`. Build-time behavior changes with `HAVE_LIBCPUPOWER_SUPPORT`. Runtime paths require privileges for scheduling, cgroups, and CPU latency controls.
