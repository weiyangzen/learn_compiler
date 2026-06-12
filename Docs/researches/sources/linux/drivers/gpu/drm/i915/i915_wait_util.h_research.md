# Research: sources/linux/drivers/gpu/drm/i915/i915_wait_util.h

## Purpose
This header provides compact wait/polling macros for i915 code that needs bounded condition waits in sleeping or atomic contexts. It avoids open-coded timeout loops and guarantees a condition check before reporting timeout.

## Important APIs/Data Structures
- `__wait_for(OP, COND, US, Wmin, Wmax)` executes optional work, checks a condition, sleeps with exponential backoff, and returns `0` or `-ETIMEDOUT`.
- `_wait_for()` and `wait_for()` wrap sleeping waits in microseconds or milliseconds.
- `_wait_for_atomic()` spins using `local_clock()` and `cpu_relax()` for short atomic polling.
- `wait_for_us()`, `wait_for_atomic_us()`, and `wait_for_atomic()` select sleeping or atomic polling with compile-time timeout checks.
- `_WAIT_FOR_ATOMIC_CHECK()` optionally warns on invalid atomic-use assumptions in debug builds.

## Control Flow
Sleeping waits compute an absolute raw-time deadline, repeatedly run `OP`, test `COND`, return success if true, return timeout after the deadline, or sleep in `usleep_range()` with bounded backoff. Atomic waits use local CPU time, temporarily enable preemption when allowed, compensate if the task migrates, and spin until success or timeout.

## Dependencies
- Kernel timekeeping: `ktime`, `ktime_get_raw()`, `local_clock()`.
- Scheduler and delay primitives: `might_sleep()`, `usleep_range()`, `preempt_disable()`, `preempt_enable()`, `cpu_relax()`.
- SMP helpers for CPU migration detection.
- Error codes such as `-ETIMEDOUT`.

## Integration Points
- Pcode request code uses `_wait_for()` and `wait_for_atomic()` to retry firmware mailbox requests.
- Other i915 register polling code can include this header when generic DRM wait helpers are not appropriate.
- Debug configuration affects atomic-context validation without changing release behavior.

## Risks
- The macros evaluate condition expressions repeatedly; callers must avoid side effects that cannot be repeated safely.
- Atomic waits can burn CPU and are capped only by the compile-time timeout restrictions.
- Sleeping waits can overshoot due to scheduler latency, so callers must tolerate conservative timeout behavior.
- The timeout units differ across wrapper macros, increasing risk of millisecond/microsecond mistakes.

## Test/Build Signals
- `BUILD_BUG_ON` requires constant timeout values for the public microsecond helpers.
- Debug builds with preempt count can warn if atomic wait helpers are called outside atomic context.
- The final condition check before timeout is an explicit correctness signal in both wait loops.
