# Research: sources/linux/tools/include/nolibc/sys/resource.h

## Purpose

`sys/resource.h` implements `getrlimit()` and `setrlimit()` for nolibc through the modern `prlimit64` syscall.

## Important APIs and Data Structures

Important APIs are `_sys_prlimit64()`, `getrlimit()`, and `setrlimit()`. The wrappers translate between user-facing `struct rlimit` and kernel `struct rlimit64`.

## Control Flow

`getrlimit()` calls `_sys_prlimit64()` for the current process with no new limit, then copies `rlim_cur` and `rlim_max` into the caller's structure. `setrlimit()` builds a `struct rlimit64` from the caller's values and passes it as the new limit.

## Dependencies

The header includes `../nolibc.h`, `../sys.h`, and `<linux/resource.h>`.

## Integration Points

It is included by `nolibc.h` and provides resource-limit control for small tools without needing the older architecture-specific `getrlimit` syscall variants.

## Risks

Width conversion between `struct rlimit` and `struct rlimit64` must be safe for the target ABI. The code copies output fields even when the syscall reports failure, so tests should account for ret value first.

## Test and Build Signals

Signals include querying `RLIMIT_NOFILE`, setting reversible soft limits in controlled tests, invalid resource errno checks, and builds across 32-bit and 64-bit targets.
