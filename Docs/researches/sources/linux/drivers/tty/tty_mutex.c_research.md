# Research: sources/linux/drivers/tty/tty_mutex.c

## Purpose
`tty_mutex.c` provides the legacy per-TTY mutex wrappers used by the TTY core. The wrappers combine locking with temporary TTY kref ownership so a `struct tty_struct` cannot be freed while code holds its legacy mutex.

## Important APIs/data structures
The exported APIs are `tty_lock()` and `tty_unlock()`. Internal or core-facing helpers include `tty_lock_interruptible()`, `tty_lock_slave()`, `tty_unlock_slave()`, and `tty_set_lock_subclass()`.

The main data structures are `struct tty_struct`, `tty->legacy_mutex`, the TTY kref manipulated by `tty_kref_get()` and `tty_kref_put()`, and the lockdep subclass `TTY_LOCK_SLAVE`.

## Control flow
`tty_lock()` increments the TTY kref and then locks `legacy_mutex`. `tty_lock_interruptible()` also takes the kref first, but drops it if the interruptible mutex acquisition fails. `tty_unlock()` unlocks the mutex and drops the kref.

`tty_lock_slave()` and `tty_unlock_slave()` are helpers for PTY master/slave coordination. They skip `NULL` TTYs and avoid locking if the supplied TTY links to itself. `tty_set_lock_subclass()` marks the mutex with the slave subclass so lockdep can distinguish nested PTY locking from ordinary locking.

## Dependencies
This file depends on TTY lifetime management from `tty_io.c`, Linux mutex and lockdep APIs, and the TTY private header for shared helpers and subclass definitions.

## Integration points
The wrappers are used throughout TTY open, close, hangup, job control, line discipline switching, and port blocking paths. `tty_release()` uses `tty_lock_slave()` to lock a PTY peer in the established order. Drivers generally observe the locked state indirectly because their open, close, hangup, and shutdown callbacks are invoked from core paths that already hold the legacy lock.

## Risks
Callers must use the wrapper pair consistently; directly locking `legacy_mutex` would skip the lifetime reference. Interruptible locking must propagate restart errors correctly after dropping the kref. PTY peer locking depends on using the slave subclass to avoid false or real lockdep inversions. Holding this mutex across driver callbacks can still expose blocking or reentrancy problems.

## Test/build signals
Build signals are basic TTY core compilation and lockdep coverage. Runtime signals include open/close races, PTY master and slave close ordering, interrupted opens, hangup during concurrent operations, and absence of use-after-free reports when TTY krefs drop during contended locking.
