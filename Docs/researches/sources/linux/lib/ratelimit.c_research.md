# Research: sources/linux/lib/ratelimit.c

## Purpose
This file implements the shared rate-limit decision helper for kernel callers. It decides whether a callback or log site should proceed based on a caller-owned `struct ratelimit_state`.

## Important APIs/Data Structures
The exported API is `___ratelimit(struct ratelimit_state *rs, const char *func)`. Key state fields are `interval`, `burst`, `flags`, `begin`, `rs_n_left`, and `lock`. Flags include `RATELIMIT_INITIALIZED` and `RATELIMIT_MSG_ON_RELEASE`.

## Control Flow
The function reads `interval` and `burst` with `READ_ONCE()` to tolerate proc-side updates. Nonpositive settings implement never-limit or always-limit behavior and clear initialization when disabling. The common path tries to take `rs->lock`; on contention it may consume an atomic burst token without resetting intervals. With the lock, it initializes the window, resets the window after `interval`, emits suppressed-callback warnings unless release reporting is requested, decrements `rs_n_left`, and records misses when suppressed.

## Dependencies
The file depends on `<linux/ratelimit.h>`, jiffies helpers, raw spinlocks, atomics, and deferred printk. The state must be initialized according to the ratelimit API before use.

## Integration Points
This helper backs many `__ratelimit()`-style logging and event suppression sites. It is designed for independent state objects rather than one global printk limiter.

## Risks
The contention fast path can allow false positives around interval reset, a deliberate tradeoff documented in the code. Negative interval or burst values trigger `WARN_ONCE()` and suggest an uninitialized state. Incorrectly sharing or modifying `ratelimit_state` without using the expected access patterns can lose or over-admit events.

## Test/Build Signals
There is no local standalone test in this work item. Build success requires the exported `___ratelimit` symbol and ratelimit state helpers from headers. Runtime signals are suppressed-callback warnings and `WARN_ONCE()` messages for invalid state.

