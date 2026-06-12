# Research: sources/linux/include/linux/ratelimit_types.h

## Purpose
This header defines the storage, constants, initialization macros, and core function declaration for kernel rate limiting.

## Important APIs/data structures
`DEFAULT_RATELIMIT_INTERVAL` is five seconds in jiffies, and `DEFAULT_RATELIMIT_BURST` is ten messages. Flags include `RATELIMIT_MSG_ON_RELEASE` and `RATELIMIT_INITIALIZED`. `struct ratelimit_state` stores a raw spinlock, interval, burst, remaining count, missed count, flags, and interval start time. Macros include `RATELIMIT_STATE_INIT_FLAGS`, `RATELIMIT_STATE_INIT`, `RATELIMIT_STATE_INIT_DISABLED`, and `DEFINE_RATELIMIT_STATE`. The core function is `___ratelimit()`, wrapped by `__ratelimit(state)`.

## Control flow
Static users instantiate a state with the macros. Runtime code passes the state to `__ratelimit()`, which records interval/burst progress and returns whether output should be allowed.

## Dependencies
It includes bit helpers, HZ parameter definitions, and raw spinlock types. Atomic fields require atomic type definitions available through the kernel include environment.

## Integration points
`ratelimit.h`, printk, warning macros, and subsystem-specific log throttling all use this storage contract. Static initialization macros support file-scope and function-static rate-limit states.

## Risks
The disabled initializer sets interval zero, which must be interpreted correctly by `___ratelimit()`. Static initialization must use the exact object name for lock initialization. Because counters are atomic but interval fields are protected by a raw spinlock, callers should use the helper API rather than modifying fields directly.

## Test/build signals
Signals include compilation of static `DEFINE_RATELIMIT_STATE()` users, disabled-state behavior, burst exhaustion and reset after interval, missed count accumulation, and lockdep-clean concurrent callers.
