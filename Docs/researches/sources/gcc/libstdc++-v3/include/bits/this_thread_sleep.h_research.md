# Research: sources/gcc/libstdc++-v3/include/bits/this_thread_sleep.h

## Purpose
This header implements the standard sleeping primitives for the current thread: `std::this_thread::sleep_for` and `std::this_thread::sleep_until`.

## Important APIs/Data Structures
The public implementation surface is the two function templates in `namespace std::this_thread`.

`sleep_for(const chrono::duration<_Rep, _Period>&)` converts a duration into a `timespec` via `chrono::__to_timeout_timespec`, then sleeps either with `nanosleep` or with an internal fallback helper.

`sleep_until(const chrono::time_point<_Clock, _Duration>&)` waits until a clock reaches a target time point, with different behavior for steady and non-steady clocks.

The only concrete data structure used locally is `timespec`.

## Control Flow
`sleep_for` immediately returns for zero or negative durations. For positive durations it computes a timeout `timespec`.

When `_GLIBCXX_USE_NANOSLEEP` is enabled, `sleep_for` loops on `::nanosleep(&__ts, &__ts)` while the call fails with `EINTR`. That means interrupted sleeps resume with the remaining time instead of failing early.

Without `nanosleep`, the file declares a helper `void __sleep_for(seconds, nanoseconds);` and forwards the split duration to that implementation.

`sleep_until` first checks `chrono::is_clock_v<_Clock>` in newer language modes. It then reads `now()`. For steady clocks it performs at most one `sleep_for(__atime - __now)` because clock monotonicity makes repeated rechecking unnecessary. For non-steady clocks it loops: sleep for the remaining duration, refresh `now()`, and continue until the target time is reached.

## Dependencies
The file depends on `<bits/chrono.h>` for durations, time points, and timeout conversion. Optional POSIX sleeping depends on `<cerrno>` and `<time.h>` under `_GLIBCXX_USE_NANOSLEEP`.

Behavior is heavily shaped by configuration macros: `__cplusplus >= 201103L`, `_GLIBCXX_USE_NANOSLEEP`, and `_GLIBCXX_NO_SLEEP`.

## Integration Points
This file is the implementation body behind the thread library's sleep functions exposed through the public thread headers.

It integrates with libstdc++ chrono internals through `chrono::__to_timeout_timespec`, and with the platform layer through either `nanosleep` or the fallback `__sleep_for` hook.

The distinction between steady and non-steady clocks is an integration point with the chrono clock model: the algorithm is specialized based on what the clock promises about monotonicity.

## Risks
For non-steady clocks, `sleep_until` can loop multiple times if the clock jumps or advances irregularly. That is correct in spirit but can lead to oversleeping or repeated wake/sleep cycles when the underlying clock source is unstable.

Signal interruption is only handled explicitly on the `nanosleep` path. The fallback helper is outside this file, so its interruption semantics have to match expectations elsewhere.

If `_GLIBCXX_NO_SLEEP` is defined, the functions are excluded entirely from this header body, so build configuration directly changes the available implementation.

## Test/Build Signals
Useful coverage points are zero/negative-duration no-op behavior, `EINTR` retry handling, steady-clock `sleep_until` taking the one-shot path, and non-steady-clock `sleep_until` taking the loop path.

The macro split between `nanosleep` and fallback sleep is the main build signal. Any portability test matrix should exercise both branches if the project supports both hosted environments.
