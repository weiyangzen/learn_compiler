# Research: sources/linux/fs/proc/uptime.c

## Purpose
Implements `/proc/uptime`, reporting system uptime and aggregate idle time in seconds.

## Important APIs/data structures
`uptime_proc_show()` formats uptime and idle values. It uses `ktime_get_boottime_ts64()`, `timens_add_boottime()`, `get_idle_time()`, `nsec_to_clock_t()`, and `USER_HZ`. `uptime_proc_ops` defines the permanent read-iter proc entry.

## Control flow
On read, the callback gets boottime, applies the current time namespace offset, sums idle time across possible CPUs using `get_idle_time()`, converts both values to clock ticks, then prints seconds and hundredths. Initialization creates the root proc entry.

## Dependencies
Depends on procfs, seq_file, CPU masks, scheduler idle accounting from `stat.c`, time namespaces, and timekeeping APIs.

## Integration points
Registered at `fs_initcall` as `/proc/uptime`. It shares `get_idle_time()` with `/proc/stat` and uses time namespace adjustment for container-visible uptime.

## Risks
Idle time is aggregated from possible CPUs and can exceed wall uptime on multicore systems by design. Time namespace adjustment must match `/proc/stat` boot-time semantics. Output format is a stable userspace ABI.

## Test/build signals
Runtime signals include two decimal values in `/proc/uptime`, increasing uptime, idle changing with CPU activity, and namespace-adjusted uptime inside time namespaces.
