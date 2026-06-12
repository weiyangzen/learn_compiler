# Research: sources/linux/tools/power/cpupower/lib/cpupower.c

## Purpose

`cpupower.c` implements shared libcpupower sysfs helpers, CPU online detection, and CPU topology discovery.

## Important APIs and Data Structures

Public functions include `is_valid_path()`, `cpupower_read_sysfs()`, `cpupower_write_sysfs()`, `cpupower_is_cpu_online()`, `get_cpu_topology()`, and `cpu_topology_release()`. It fills `struct cpupower_topology` and `struct cpuid_core_info` from sysfs topology files.

## Control Flow

Generic helpers open/read/write sysfs paths. CPU online detection checks for `cpuN`, treats missing `online` as online on non-hotplug kernels, and parses the online file. Topology allocates an array for all configured CPUs, reads package/core IDs and `core_cpus_list`, sorts to count physical cores by CPU list, sorts again by package/core/cpu, counts packages, and returns the CPU count.

## Dependencies

It depends on `/sys/devices/system/cpu`, POSIX file/stat APIs, `sysconf(_SC_NPROCESSORS_CONF)`, qsort, and internal constants from `cpupower_intern.h`.

## Integration Points

Other libcpupower modules use the sysfs helpers, and CLI/bindings use topology and online-state functions directly.

## Risks

`CPULIST_BUFFER` is only 5 bytes, which can truncate larger CPU list strings. `cpupower_write_sysfs()` writes `buflen - 1`, so callers must understand its length convention. Topology counting assumes at least one configured CPU and sortable sysfs data.

## Test and Build Signals

Signals include topology counts matching sysfs/lscpu, correct online/offline detection, safe release of allocated topology arrays, and successful reads/writes through dependent cpufreq/cpuidle APIs.
