# Research: sources/linux/tools/perf/util/cap.c

## Purpose
Provides a small capability probe used by perf to decide whether the current process has a requested Linux capability.

## Important APIs/data structures
Exports `perf_cap__capable(int cap, bool *used_root)`. It uses `_LINUX_CAPABILITY_VERSION_3`, `struct __user_cap_header_struct`, and an array of `struct __user_cap_data_struct`.

## Control flow
The function calls `capget` through `syscall(SYS_capget)`. If the kernel adjusts the header version, it may retry. On syscall failure it records that the root fallback was used and returns whether `geteuid() == 0`. On success it selects the effective capability word, handling capabilities above bit 31 only when version 3 data is available.

## Dependencies
Depends on `cap.h`, perf debug logging, Linux capability headers, errno, string, syscall, and unistd.

## Integration points
Consumers use it for permission-sensitive perf features such as perf monitoring, BPF, or syslog-related access checks.

## Risks
The fallback root check is coarser than capability checks and is surfaced only through `used_root`. For unsupported high capability numbers on old capability formats, the function returns false.

## Test/build signals
Build requires Linux capability definitions and `SYS_capget`. Runtime tests should cover permitted and denied capabilities, old-kernel fallback behavior where possible, and `used_root` reporting.
