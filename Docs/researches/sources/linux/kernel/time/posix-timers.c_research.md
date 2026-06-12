# Research: sources/linux/kernel/time/posix-timers.c

## Purpose
This file is the core POSIX clocks and interval timers implementation. It exposes timer and clock syscalls, manages per-process POSIX timer IDs, dispatches behavior through `struct k_clock`, drives hrtimer-backed realtime/monotonic/boottime/TAI timers, handles signal queueing/rearming/overruns, and initializes the global POSIX timer hash and slab cache.

## Important APIs/data structures
Major syscall paths include `timer_create`, `timer_gettime`, `timer_getoverrun`, `timer_settime`, `timer_delete`, `clock_settime`, `clock_gettime`, `clock_adjtime`, `clock_getres`, and `clock_nanosleep`, plus compat/time32 variants. Key helpers are `posixtimer_deliver_signal()`, `posix_timer_queue_signal()`, `common_timer_get()`, `common_timer_set()`, `posix_timer_set_common()`, `common_timer_del()`, `exit_itimers()`, and `do_clock_adjtime()`. Important structures include `struct timer_hash_bucket`, global `__timer_data`, `struct k_itimer`, `struct k_clock`, and each process `signal_struct::posix_timers`.

## Control flow
Timer creation resolves a `k_clock` from `clockid_to_kclock()`, allocates a `k_itimer`, reserves a process-local timer ID in a signal-scoped hash, validates `sigevent`, copies the ID to userspace, calls the clock-specific create hook, and only then marks the timer valid by clearing the low-bit invalid marker in `it_signal`. Timer lookup uses RCU plus `it_lock` validation. Timer set increments `it_signal_seq`, optionally reads the old state, cancels or retries around a running callback, sets interval and overrun state, maps namespace-adjusted absolute expiry, and arms via the clock hook. Hrtimer expiry queues a signal and leaves interval rearming to the signal delivery path, where sequence checks drop stale queued signals and update `si_overrun`. Deletion invalidates under siglock, waits out running callbacks, removes list/hash entries, and drops references.

## Dependencies
The file depends on hrtimers, timekeeping, time namespaces, signal queues, PID references, RCU, slab caches, jhash, ucounts/sigpending limits, compat syscall conversion, and clock-specific providers declared in `posix-timers.h`: CPU timers, dynamic POSIX clocks, alarm timers, and auxiliary clocks.

## Integration points
`posix-cpu-timers.c` implements `clock_posix_cpu`, `clock_process`, and `clock_thread` for this dispatch layer. Alarm and dynamic clocks plug into the same `k_clock` table. Signal delivery paths call `posixtimer_deliver_signal()`. Process exit calls `exit_itimers()` to clean all timers. Time namespace conversion is applied for monotonic/boottime absolute sleeps and timer arming.

## Risks
Timer lifetime is subtle: IDs must not be reused until invalidation, hash removal, queued-signal references, and RCU freeing are all safe. Sequence counters prevent stale queued signals from rearming modified timers; missing a sequence bump can cause wrong delivery. `TIMER_RETRY` loops must not touch a timer after dropping locks unless an RCU/reference guarantee exists. Realtime relative timers are internally shifted to monotonic behavior, so `kclock` and `it_clock` must stay consistent with POSIX semantics.

## Test/build signals
Signals include syscall ABI tests for create/set/get/delete, overrun counts, SIGEV_NONE, SIGEV_THREAD_ID, CRIU restore IDs through `posixtimer_create_prctl()`, process exit cleanup, time namespace sleeps, clock adjustment, and compat 32-bit time syscalls. Build coverage should include `CONFIG_POSIX_TIMERS`, `CONFIG_COMPAT`, `CONFIG_COMPAT_32BIT_TIME`, alarm timers, CPU timers, dynamic clocks, and auxiliary clocks.
