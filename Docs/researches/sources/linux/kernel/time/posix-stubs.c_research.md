# Research: sources/linux/kernel/time/posix-stubs.c

## Purpose
This file provides reduced clock syscall implementations when full POSIX timers are disabled. It keeps basic `CLOCK_REALTIME`, `CLOCK_MONOTONIC`, and `CLOCK_BOOTTIME` support for time reading, realtime setting, resolution queries, and nanosleep while rejecting unsupported clocks and omitting POSIX interval timer management.

## Important APIs/data structures
The file defines syscall bodies for `clock_settime`, `clock_gettime`, `clock_getres`, and `clock_nanosleep`, plus 32-bit compat variants under `CONFIG_COMPAT_32BIT_TIME`. `do_clock_gettime()` is the local helper that maps the small supported clock set into `timespec64`. It relies on `struct timespec64`, `ktime_t`, restart-block nanosleep fields, and user-copy helpers such as `get_timespec64()` and `put_timespec64()`.

## Control flow
`clock_settime()` accepts only `CLOCK_REALTIME`, copies a user timespec, and calls `do_sys_settimeofday64()`. `clock_gettime()` calls `do_clock_gettime()`, which switches on the clock ID and applies time namespace offsets for monotonic and boottime clocks. `clock_getres()` returns `hrtimer_resolution` for the three supported clocks. `clock_nanosleep()` validates the clock and requested time, clears the remainder pointer for absolute sleeps, initializes the restart block, adjusts absolute sleeps to host namespace time via `timens_ktime_to_host()`, and delegates to `hrtimer_nanosleep()`.

## Dependencies
The file depends on generic timekeeping accessors, hrtimer nanosleep, time namespace adjustment helpers, syscall/user-copy wrappers, and old-time32 conversion helpers when compat time is enabled. It intentionally avoids the `k_clock` dispatch table and POSIX timer hash/cache machinery used by `posix-timers.c`.

## Integration points
This file is selected only for builds without `CONFIG_POSIX_TIMERS`; it supplies syscall symbols that otherwise come from `posix-timers.c`. It must remain ABI-compatible for the subset of clock syscalls that minimal userspace, including init systems, may require. It also integrates with the same restart-block nanosleep path used by the full POSIX timer implementation.

## Risks
The main risk is behavioral drift from the full implementation for the clocks this stub preserves, especially time namespace handling and restart semantics. Another risk is accidentally accepting unsupported clocks, which would imply timer or dynamic-clock support that is not built. `clock_getres()` currently writes to `tp` unconditionally after clock validation, so callers passing NULL are not treated like the full implementation.

## Test/build signals
Useful build signals are `CONFIG_POSIX_TIMERS=n` kernels with and without `CONFIG_COMPAT_32BIT_TIME`. Runtime checks should cover realtime set permissions, realtime/monotonic/boottime reads, nanosleep interruption and restart-copyout behavior, namespace-adjusted absolute sleeps, and expected `-EINVAL` for unsupported clocks.
