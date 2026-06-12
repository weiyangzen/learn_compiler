# Research: sources/linux/samples/bpf/cpustat_user.c

## Purpose
Loads the CPU residency BPF program, periodically reads cstate/pstate duration maps, and prints a simple terminal table.

## Important APIs/Data Structures
Uses `struct cpu_stat_data`, global map fds `cstate_map_fd` and `pstate_map_fd`, and helpers `cpu_stat_print`, `cpu_stat_update`, `cpu_stat_inject_cpu_idle_event`, `cpu_stat_inject_cpu_frequency_event`, and `int_exit`.

## Control Flow
`main` opens `<argv0>_kern.o`, finds and attaches `bpf_prog1`, locates maps, injects initial idle/frequency events, installs signal handlers, then prints updated map values every five seconds. Signal exit injects final events before printing.

## Dependencies
Depends on libbpf, sched affinity APIs, cpufreq sysfs path `/sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq`, root privileges for cpufreq writes, and the paired kernel BPF object.

## Integration Points
Pairs with `cpustat_kern.c` maps and tracepoints. Built as the `cpustat` sample user program by `samples/bpf/Makefile`.

## Risks
Only the first program is explicitly found and attached, so attaching all intended tracepoint programs depends on libbpf behavior and object layout. The highest frequency string is `12000000`, which appears inconsistent with the kernel-side 1.2 GHz OPP table. Map lookup return values are not checked in `cpu_stat_update`.

## Test/Build Signals
Runtime success shows a refreshed table of cstate and pstate milliseconds. Failures appear as object load/map lookup/attach errors or inability to write cpufreq sysfs.
