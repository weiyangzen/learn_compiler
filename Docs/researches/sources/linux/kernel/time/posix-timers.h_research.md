# Research: sources/linux/kernel/time/posix-timers.h

## Purpose
This header defines the private contract between the POSIX timer core and clock-specific timer backends. It centralizes timer state values, the `k_clock` operation table, external clock provider declarations, and shared helper prototypes used by POSIX hrtimer and CPU timer implementations.

## Important APIs/data structures
`enum posix_timer_state` defines `POSIX_TIMER_DISARMED`, `POSIX_TIMER_ARMED`, and `POSIX_TIMER_REQUEUE_PENDING`. `struct k_clock` contains function pointers for clock resolution, set/get, namespace-root ktime reads, adjustment, nanosleep, timer create/set/delete/get/rearm/forward/remaining/cancel/arm, and wait-running behavior. The header declares provider objects such as `clock_posix_cpu`, `clock_posix_dynamic`, `clock_process`, `clock_thread`, `alarm_clock`, and `clock_aux`. Shared functions include `posix_timer_queue_signal()`, `common_timer_get()`, `common_timer_set()`, `posix_timer_set_common()`, and `common_timer_del()`.

## Control flow
The header does not execute control flow itself; it defines the dispatch shape used by `clockid_to_kclock()` in `posix-timers.c`. Syscall code resolves a clock ID to one of these providers, then invokes only the hooks supported by that clock. Generic hrtimer clocks use the common helpers; CPU timers override timer operations with CPU-accounting-specific implementations.

## Dependencies
The header assumes definitions from POSIX timer, hrtimer, timekeeping, and signal-related kernel headers through its includers. Its `k_clock` methods use `clockid_t`, `timespec64`, `ktime_t`, `__kernel_timex`, `k_itimer`, and `itimerspec64`.

## Integration points
`posix-timers.c` is the primary consumer and producer of the common helpers. `posix-cpu-timers.c` exports CPU-specific `k_clock` instances that conform to this interface. Alarm, dynamic, and auxiliary clock implementations outside the listed set also plug into the same declarations. The state enum is shared between generic hrtimer timers and CPU timers to coordinate signal delivery and requeue semantics.

## Risks
Because this header is a cross-backend ABI inside the kernel, hook semantics must stay precise. A backend that omits `clock_get_ktime` cannot use generic timer get/rearm logic. Backends returning `TIMER_RETRY` must provide a correct `timer_wait_running()` implementation. State transitions must match `posix-timers.c` expectations or timer gettime, deletion, and overrun reporting can become inconsistent.

## Test/build signals
Build signals come from all configurations that include POSIX timers and any optional clock backend. Useful behavioral checks are that generic hrtimer, CPU, alarm, and dynamic clocks all satisfy the same syscall semantics through this operation table.
