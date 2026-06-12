# Research: sources/linux/drivers/acpi/acpica/exmutex.c

## Purpose
`exmutex.c` implements AML mutex acquire/release behavior, including reentrant acquisition by the owning thread, sync-level enforcement, global-lock special handling, and force-release of outstanding mutexes when an interpreter thread exits.

## Important APIs and data structures
- `acpi_ex_acquire_mutex_object()`
- `acpi_ex_acquire_mutex()`
- `acpi_ex_release_mutex_object()`
- `acpi_ex_release_mutex()`
- `acpi_ex_release_all_mutexes()`
- List helpers: `acpi_ex_link_mutex()`, `acpi_ex_unlink_mutex()`
- Data structures: `struct acpi_thread_state`, per-mutex `prev/next`, `owner_thread`, `thread_id`, `acquisition_depth`, `sync_level`, `original_sync_level`.

## Control flow
`acpi_ex_acquire_mutex_object()` is the low-level primitive used both by AML mutex acquisition and the external/global-lock interfaces. If the same thread already owns the mutex, it just increments `acquisition_depth`. Otherwise it waits on either the ACPI global lock (`acpi_ev_acquire_global_lock()`) or the OS mutex, then records ownership metadata.

`acpi_ex_acquire_mutex()` adds AML-specific policy. It requires a valid thread state, rejects acquisitions whose mutex sync level is below the thread’s current sync level, acquires the mutex object with the caller’s timeout, and on first acquisition records the owner thread, saves the previous sync level, raises the thread’s current sync level, and links the mutex at the head of the thread’s acquired-mutex list.

`acpi_ex_release_mutex_object()` decrements `acquisition_depth`, unlinks the mutex from the owner’s list when the final release occurs, releases the OS mutex or global lock, and clears `thread_id`.

`acpi_ex_release_mutex()` validates ownership, thread identity, and sync-level ordering. It allows any thread to release the global lock, but ordinary AML mutexes must be released by their owner. It restores the previous sync level from the head of the acquired-mutex list after the final release.

`acpi_ex_release_all_mutexes()` walks the thread’s acquired-mutex list on interpreter-thread exit, force-releasing each mutex in list order, restoring sync levels as it goes, and clearing ownership metadata.

## Dependencies
- Global-lock helpers from `acevents.h`.
- Interpreter wait helper `acpi_ex_system_wait_mutex()`.
- Namespace name helpers for diagnostics.

## Integration points
- `evxface.c` exposes the external ACPI global-lock APIs on top of `acpi_ex_acquire_mutex_object()` and `acpi_ex_release_mutex_object()`.
- `exfield.c` may acquire the global lock around field accesses.
- Mutex objects themselves are created in `excreate.c`.

## Risks
- Correct sync-level tracking depends on the per-thread linked list and `original_sync_level` migration in `acpi_ex_unlink_mutex()`.
- Reentrant acquisition is supported only for the same thread ID; cross-thread misuse returns explicit AML ownership/order errors.
- `acpi_ex_release_all_mutexes()` intentionally delays forced cleanup until thread exit, not method exit, which can surprise readers expecting strictly lexical mutex ownership.

## Test/build signals
- Strong signals include reentrant acquire/depth behavior, rejection of invalid release owners or sync-level order violations, correct global-lock special handling, and cleanup of all owned mutexes on thread exit.
