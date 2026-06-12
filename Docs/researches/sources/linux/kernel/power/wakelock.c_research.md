# Research: sources/linux/kernel/power/wakelock.c

## Purpose
`wakelock.c` implements the userspace wakelock compatibility interface on top of kernel wakeup sources. It lets privileged userspace create named wake locks, activate them indefinitely or with a timeout, release them, list active/inactive locks, and optionally garbage-collect old inactive locks.

## Important APIs/Data Structures
- `struct wakelock` stores a name, rbtree node, associated `struct wakeup_source`, and optional LRU node.
- `wakelocks_tree` indexes wakelocks by name; `wakelocks_lock` serializes all tree and LRU operations.
- `pm_show_wakelocks(char *buf, bool show_active)` formats active or inactive wakelock names for sysfs.
- `pm_wake_lock(const char *buf)` parses a name and optional timeout, creates the wakelock if needed, and activates its wakeup source.
- `pm_wake_unlock(const char *buf)` looks up an existing wakelock and relaxes its wakeup source.
- Optional limit and GC helpers enforce `CONFIG_PM_WAKELOCKS_LIMIT` and collect inactive wakelocks after `WL_GC_TIME_SEC` once `WL_GC_COUNT_MAX` unlocks have occurred.

## Control Flow
Reading `/sys/power/wake_lock` or `/sys/power/wake_unlock` through `main.c` calls `pm_show_wakelocks()` with active or inactive filtering. Writing `wake_lock` requires `CAP_BLOCK_SUSPEND`, parses the first whitespace-delimited token as the name, treats the remaining token as a nanosecond timeout if present, looks up or creates the wakelock, and calls `__pm_stay_awake()` or `__pm_wakeup_event()`.

Writing `wake_unlock` requires the same capability, strips a trailing newline, finds the existing wakelock without creating a new one, calls `__pm_relax()`, marks it recently used, and triggers optional GC. GC scans the LRU list from oldest entries, checks wakeup-source active state and idle time, and unregisters stale inactive sources.

## Dependencies
- Wakeup-source core APIs: `wakeup_source_register()`, `wakeup_source_unregister()`, `__pm_stay_awake()`, `__pm_wakeup_event()`, and `__pm_relax()`.
- Rbtree, mutex, workqueue, hrtimer/time helpers, capability checks, string parsing, and sysfs formatting.
- `main.c` provides the sysfs attributes that call these functions.

## Integration Points
- `/sys/power/wake_lock` activates locks and lists active lock names.
- `/sys/power/wake_unlock` relaxes locks and lists inactive lock names.
- Wake locks participate in the global wakeup-source accounting used by suspend and wakeup-count logic.
- Android-compatible userspace can use this interface when `CONFIG_PM_WAKELOCKS` is enabled.

## Risks
- Names are persistent until GC or reboot; without a configured limit or GC, hostile or buggy userspace can grow memory usage.
- Timeout parsing accepts nanoseconds and converts upward to milliseconds for wakeup-source events, so precision is rounded.
- The limit check uses the current count before incrementing; configuration choices determine whether a boundary value is allowed.
- GC depends on inactivity time and unlock activity, so stale inactive entries may remain for a while.

## Test/Build Signals
- Build requires `CONFIG_PM_WAKELOCKS`; GC and limit behavior require their respective config options.
- Runtime tests can write `name`, `name <timeout_ns>`, and matching unlock names through `/sys/power` and observe active/inactive lists.
- Permission tests should verify `CAP_BLOCK_SUSPEND` enforcement.
- Wakeup-source tracing or `/sys/kernel/debug/wakeup_sources` can confirm activation and relaxation effects.
