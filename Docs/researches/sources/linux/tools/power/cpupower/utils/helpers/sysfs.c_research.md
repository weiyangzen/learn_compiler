# Research: sources/linux/tools/power/cpupower/utils/helpers/sysfs.c

## Purpose
This file implements sysfs helpers for CPU online status and cpuidle state/driver/governor data. It is the low-level file I/O layer behind cpuidle library-style operations in cpupower.

## Important APIs/Data Structures
Public APIs include `sysfs_read_file`, `sysfs_is_cpu_online`, `sysfs_idlestate_file_exists`, `sysfs_idlestate_read_file`, `sysfs_is_idlestate_disabled`, `sysfs_idlestate_disable`, `sysfs_get_idlestate_latency`, `sysfs_get_idlestate_usage`, `sysfs_get_idlestate_time`, `sysfs_get_idlestate_name`, `sysfs_get_idlestate_desc`, `sysfs_get_idlestate_count`, `sysfs_get_cpuidle_governor`, `sysfs_get_cpuidle_driver`, `sysfs_get_sched`, and `sysfs_set_sched`.

## Control Flow
The generic reader opens a sysfs file, reads up to buffer length minus one, NUL-terminates, and returns bytes read or zero. Online detection checks `cpuX` existence, treats missing `online` file as online for kernels without hotplug, and parses a 0/1 value. Idle-state helpers build `cpuX/cpuidle/stateY` paths, read string or numeric files through table-driven helpers, and write `disable` values when supported. Cpuidle governor and driver are read from system-wide cpuidle files, preferring `current_governor_ro`.

## Dependencies
It depends on `/sys/devices/system/cpu`, POSIX file/stat APIs, libc conversion/allocation, and constants in `sysfs.h`.

## Integration Points
`cpuidle-info.c`, `cpuidle-set.c`, and `idle_monitor/cpuidle_sysfs.c` consume this data directly or through cpuidle wrappers. Generic cpupower commands use `sysfs_is_cpu_online` to skip offline CPUs.

## Risks
`sysfs_idlestate_disable` writes `sizeof(disable)` bytes from a string buffer rather than `strlen(value)`, likely sending extra NUL bytes. String getters allocate with `strdup`; callers must free. `sysfs_get_sched` and `sysfs_set_sched` are stubs returning `-ENODEV`. Numeric parsers do not clear errno before `strtoull`, so stale errno could theoretically affect results.

## Test/Build Signals
Runtime tests should exercise CPUs with and without hotplug `online`, cpuidle state counts, missing `disable` support, string trimming, governor fallback, and invalid numeric sysfs content. `cpupower idle-info` and `idle-set` are key integration tests.
