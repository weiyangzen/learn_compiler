# Research: sources/linux/include/uapi/linux/resource.h

## Purpose
Defines resource-usage, resource-limit, priority, and rlimit constants for process resource accounting ABIs.

## Important APIs/Data Structures
Important structures are `struct rusage`, `struct rlimit`, and `struct rlimit64`; constants include `RUSAGE_*`, resource IDs (`RLIMIT_CPU`, `RLIMIT_FSIZE`, etc. when provided by asm includes), `RLIM_INFINITY`, priority ranges, and `PRIO_*` selectors.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `rusage`, `rlimit`, `rlimit64`. Representative enums: none found in this header. Representative macros: `_UAPI_LINUX_RESOURCE_H`, `RUSAGE_SELF`, `RUSAGE_CHILDREN`, `RUSAGE_BOTH`, `RUSAGE_THREAD`, `RLIM64_INFINITY`, `PRIO_MIN`, `PRIO_MAX`, `PRIO_PROCESS`, `PRIO_PGRP`, `PRIO_USER`, `_STK_LIM`, `MLOCK_LIMIT`.

## Control Flow
Syscalls such as `getrusage`, `getrlimit`, `setrlimit`, `prlimit64`, `getpriority`, and `setpriority` use these structures and constants to report accounting or apply limits.

## Dependencies
Includes `linux/time.h`, `linux/types.h`, and `asm/resource.h` for architecture-specific resource constants. Direct includes: `linux/time_types.h`, `linux/types.h`, `asm/resource.h`. Include guard: `_UAPI_LINUX_RESOURCE_H`.

## Integration Points
Used by libc, shells, service managers, containers, schedulers, and resource-limit tests.

## Risks
Timeval layout, 32-bit versus 64-bit limit width, and architecture-specific constants affect compatibility. Changing infinity values or resource numbering would break policy tools.

## Test/Build Signals
Signals include libc compile compatibility, syscall selftests for rlimit/prlimit/getrusage, compat tests for `rlimit` versus `rlimit64`, and priority API tests.
