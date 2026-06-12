# Research: sources/linux/include/linux/posix-timers_types.h

## Purpose
Defines shared POSIX CPU timer type containers and clock-id bitfield macros.

## Important APIs/data structures
Macros include `CPUCLOCK_PID()`, `CPUCLOCK_PERTHREAD()`, `CPUCLOCK_WHICH()`, `CPUCLOCK_PROF`, `CPUCLOCK_VIRT`, `CPUCLOCK_SCHED`, `CPUCLOCK_MAX`, `CLOCKFD`, and `CLOCKFD_MASK`. With `CONFIG_POSIX_TIMERS`, it defines `struct posix_cputimer_base`, `struct posix_cputimers`, and `struct posix_cputimers_work`.

## Control flow
Clock IDs encode a pid or file descriptor in the high bits and clock type/thread scope in the low bits. Task and signal structures embed `posix_cputimers` to hold per-clock timer queues and expiry state.

## Dependencies
The header uses mutex type declarations, timerqueue types, callback-head/task-work types through included type headers, and base integer types.

## Integration points
`posix-timers.h`, scheduler CPU accounting, signal structures, task structures, and POSIX clock syscalls consume these definitions.

## Risks
Bitfield encodings are ABI-sensitive and must remain consistent with helpers in `posix-timers.h`. Disabled `CONFIG_POSIX_TIMERS` leaves `struct posix_cputimers` empty, so code must be Kconfig-aware.

## Test/build signals
Compile POSIX timer enabled and disabled builds. Tests should validate process/thread CPU clock ID encoding and queue initialization for PROF, VIRT, and SCHED timers.
