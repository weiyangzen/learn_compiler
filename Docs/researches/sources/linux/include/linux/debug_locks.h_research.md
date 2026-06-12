# Research: sources/linux/include/linux/debug_locks.h

## Purpose
`debug_locks.h` declares global lock-debugging controls and diagnostic helpers used by lockdep and related debug code. It provides a common way to disable lock debugging after an inconsistency and report warnings once.

## Important APIs/data structures
Global flags are `debug_locks` and `debug_locks_silent`. `__debug_locks_off()` atomically clears `debug_locks`; `debug_locks_off()` is the external generic entry point. `DEBUG_LOCKS_WARN_ON()` disables lock debugging and emits a warning when a condition trips outside oops handling. Optional helpers include `locking_selftest()`, `debug_show_all_locks()`, `debug_show_held_locks()`, `debug_check_no_locks_freed()`, and `debug_check_no_locks_held()`.

## Control flow
Lock debugging code checks suspicious conditions through the macros. On failure, lock debugging is turned off so subsequent reports do not cascade, and diagnostics may be printed unless silenced. Lockdep-enabled builds expose lock dump and validation hooks; non-lockdep builds compile them to no-ops.

## Dependencies
The header uses atomic exchange, cache annotations, instrumentation delimiters, WARN infrastructure, lockdep configuration, and `struct task_struct` for held-lock reporting.

## Integration points
It integrates lockdep, SMP-specific lock warnings, debug selftests, and memory-free checks for embedded locks. Callers across kernel subsystems use it to fail closed on lock-debugging corruption.

## Risks
Once debugging is disabled, later lock issues may not be reported. `DEBUG_LOCKS_WARN_ON()` is intentionally heavy and changes global debug state, so it should only guard real lock-debug consistency failures. SMP warnings compile away on non-SMP builds.

## Test/build signals
Build signals include `CONFIG_LOCKDEP`, `CONFIG_SMP`, and `CONFIG_DEBUG_LOCKING_API_SELFTESTS` combinations. Runtime signals include lock selftests, lockdep dumps, and warnings that clear `debug_locks` exactly once for a given failure class.
