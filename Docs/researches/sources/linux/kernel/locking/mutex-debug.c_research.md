# Research: sources/linux/kernel/locking/mutex-debug.c

## Purpose

`mutex-debug.c` implements debug-only support routines for mutex waiters and mutex lifetime checks. It initializes poison/debug fields, validates waiter and owner state during wait-list operations, supports devm-managed mutex destruction, and marks destroyed mutexes unusable.

## Important APIs and data structures

- `debug_mutex_lock_common()` initializes a `struct mutex_waiter` with debug poison, self `magic`, list head, and ww-mutex poison context.
- `debug_mutex_wake_waiter()`, `debug_mutex_add_waiter()`, `debug_mutex_remove_waiter()`, and `debug_mutex_free_waiter()` validate waiter list state, blocked-on state, task association, and poison freed waiters.
- `debug_mutex_unlock()` verifies `lock->magic == lock` while lock debugging is active.
- `debug_mutex_init()` sets the mutex magic pointer.
- `__devm_mutex_init()` registers `devm_mutex_release()` so device-managed mutexes call `mutex_destroy()`.
- `mutex_destroy()` warns if the mutex is locked and clears `lock->magic`.

## Control flow

Mutex core code calls these helpers around wait-list operations while holding `lock->wait_lock` where required. Waiter allocation/setup starts with `debug_mutex_lock_common()`. Adding a waiter validates that the task is not already blocked; waking and removing validate magic and task ownership; freeing ensures the waiter is no longer linked and poisons it. Mutex initialization sets `magic`, unlock checks it, and destroy clears it after checking the mutex is unlocked. Device-managed initialization simply installs a cleanup action that destroys the mutex when the device resource is released.

## Dependencies

The file depends on `linux/mutex.h`, scheduler blocked-on helpers, poison values, lockdep assertions, debug lock state, device-managed resource APIs, and internal mutex definitions from `mutex.h`. It uses `DEBUG_LOCKS_WARN_ON()` for diagnostics and exports `__devm_mutex_init()` and `mutex_destroy()`.

## Integration points

The main mutex implementation calls these routines when mutex debugging is enabled. Device drivers can use devm mutex initialization through the exported GPL symbol. Lockdep integration appears through `lockdep_assert_held(&lock->wait_lock)` and through the blocked-on tracking checks used by scheduler/debug infrastructure.

## Risks

These routines assume callers hold the correct internal wait lock for waiter-list operations; missing that lock can make diagnostics racy. Clearing `magic` in `mutex_destroy()` intentionally makes later use invalid, so destroying a live or statically reused mutex will cause follow-on debug failures. The helpers check debug invariants but do not implement locking semantics themselves; they must stay aligned with the main mutex wait-list code.

## Test/build signals

Build coverage depends on mutex debug configuration and availability of device-managed resource APIs. Runtime signals include `DEBUG_LOCKS_WARN_ON()` reports for double blocking, invalid waiter magic, freeing linked waiters, unlocking uninitialized/destroyed mutexes, and destroying locked mutexes. Driver tests using devm mutex cleanup should show `mutex_destroy()` being reached without locked-mutex warnings.
