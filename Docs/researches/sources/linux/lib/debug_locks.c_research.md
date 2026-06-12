# Research: sources/linux/lib/debug_locks.c

## Purpose
This file provides common global state and shutdown behavior for kernel lock debugging facilities. It centralizes the policy that after the first detected locking bug, further lock-debug reports can be suppressed.

## Important APIs/Data Structures
The exported globals are `int debug_locks` and `int debug_locks_silent`. The exported function is `debug_locks_off()`, which calls `__debug_locks_off()` and optionally enables verbose console output through `console_verbose()`.

## Control Flow
`debug_locks_off()` checks whether lock debugging is still enabled, attempts to atomically turn it off with `__debug_locks_off()`, and, if the transition succeeded and silent mode is not set, makes the console verbose and returns 1. Otherwise it returns 0.

## Dependencies
The file depends on lock-debug headers and lock primitive headers for shared declarations: rwsems, mutexes, spinlocks, and `<linux/debug_locks.h>`. It also depends on export support for module visibility.

## Integration Points
Spinlock, mutex, rwsem, lockdep, and test-suite code can observe `debug_locks` or call `debug_locks_off()` when a lock bug is detected. The locking testsuite can set `debug_locks_silent` for expected failures.

## Risks
Incorrectly toggling the global can hide later lock diagnostics. The one-way shutdown behavior is intentional, so callers must not use it as a temporary control. Since this is a global facility, changes can alter diagnostics across many lock classes.

## Test/Build Signals
Build signals are export and declaration consistency. Runtime signals include lockdep or locking selftests that verify first failure reporting, silent failure mode, and the return value from `debug_locks_off()`.
