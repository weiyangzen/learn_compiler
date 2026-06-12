# Research: sources/linux/include/linux/ratelimit.h

## Purpose
This header provides inline helpers and warning macros for kernel message rate limiting around `struct ratelimit_state`.

## Important APIs/data structures
`ratelimit_state_init()` zeroes and initializes a state with interval and burst values. `ratelimit_default_init()` uses default constants. Miss accounting helpers increment, read, and reset `missed`. `ratelimit_state_reset_interval()` changes the interval under the raw spinlock, clears initialized state, resets remaining budget, and clears missed count. `ratelimit_state_exit()` optionally reports suppressed lines on release. `ratelimit_set_flags()` assigns flags. `printk_ratelimit_state` is the global printk state. `WARN_ON_RATELIMIT()` and `WARN_RATELIMIT()` wrap warnings when `CONFIG_PRINTK` is enabled.

## Control flow
Callers initialize a state, call `__ratelimit()` through macros or directly before logging, and optionally report suppressed messages at state teardown. Warning macros evaluate the condition and emit only when the state permits another message.

## Dependencies
It includes ratelimit types, scheduler state for `current->comm`, and spinlocks. It depends on printk and warning infrastructure.

## Integration points
Logging-heavy subsystems use this with printk, WARN, and custom rate-limited messages. It builds on `ratelimit_types.h` for storage and on `___ratelimit()` for the core algorithm.

## Risks
Reinitializing or changing intervals without holding the helper's lock can race with concurrent loggers. `ratelimit_set_flags()` directly assigns flags with no locking. Suppressed-line reporting requires `RATELIMIT_MSG_ON_RELEASE`.

## Test/build signals
Signals include builds with and without `CONFIG_PRINTK`, repeated warning tests that suppress after burst, interval reset behavior, missed count reporting on exit, and concurrent logging under lockdep.
