# Research: sources/linux/kernel/time/time.c

## Purpose
`time.c` implements legacy and compatibility wall-clock system call entry points for reading and setting realtime, plus the shared timezone update path. It bridges user ABI structures (`time`, `stime`, `gettimeofday`, `settimeofday`, and 32-bit variants) to the core timekeeping routines in `timekeeping.c`.

## Important APIs/Data Structures
- `struct timezone sys_tz`: exported global timezone state copied to userspace by `gettimeofday()` and consumed by first-time clock warp behavior.
- `SYSCALL_DEFINE1(time)`, `SYSCALL_DEFINE1(stime)`: old `time_t` ABI paths enabled by `__ARCH_WANT_SYS_TIME`.
- `SYSCALL_DEFINE1(time32)`, `SYSCALL_DEFINE1(stime32)`: 32-bit compatibility time ABI paths under `CONFIG_COMPAT_32BIT_TIME`.
- `SYSCALL_DEFINE2(gettimeofday)`: returns realtime seconds/useconds and optional timezone.
- `SYSCALL_DEFINE2(settimeofday)`: imports old timeval/timezone from userspace and delegates to `do_sys_settimeofday64()`.
- `do_sys_settimeofday64()`: common kernel helper that validates wall time and timezone, runs security hooks, updates `sys_tz`, optionally warps the clock, and calls `do_settimeofday64()`.

## Control Flow
Read-only calls fetch current realtime through `ktime_get_real_seconds()` or `ktime_get_real_ts64()`, convert to the legacy ABI units, and copy results with `put_user()` or `copy_to_user()`. Invalid user pointers return `-EFAULT`.

Set paths import user data first, normalize it to `struct timespec64`, call `security_settime64()`, then call `do_settimeofday64()` when a wall-clock value is provided. `do_sys_settimeofday64()` also validates timezone minutes west against the plus/minus 15 hour range, stores `sys_tz`, updates the vsyscall timezone view, and on the first timezone-only update calls `timekeeping_warp_clock()` to compensate local-time persistent clocks.

## Dependencies
This file depends on Linux syscall, user-copy, security, capability, timex, and timekeeper headers. Its actual clock state mutations are delegated to `do_settimeofday64()`, `timekeeping_warp_clock()`, and `update_vsyscall_tz()`.

## Integration Points
- System call table entries map architecture-selected legacy ABI names to these definitions.
- The security layer gates clock changes through `security_settime64()`.
- `timekeeping.c` supplies realtime reads, wall-clock updates, and timezone warp behavior.
- VDSO/vsyscall state is notified when timezone changes.

## Risks
- Legacy ABI conversion can truncate on 32-bit or old-time interfaces by design; callers must not mistake these for Y2038-safe interfaces.
- `settimeofday()` validates microseconds before multiplying by `NSEC_PER_USEC`; off-by-one validation changes would alter ABI behavior.
- The `firsttime` timezone warp is global static state. Incorrect ordering during early boot can permanently skip or double-apply the local-to-UTC adjustment.

## Test/Build Signals
- Build coverage depends on `__ARCH_WANT_SYS_TIME`, `__ARCH_WANT_SYS_TIME32`, and `CONFIG_COMPAT_32BIT_TIME`.
- Runtime coverage should exercise null and non-null `tv`/`tz` combinations, invalid user pointers, invalid timezone ranges, invalid timeval microseconds, permission failures from `security_settime64()`, and the first timezone-only warp path.
