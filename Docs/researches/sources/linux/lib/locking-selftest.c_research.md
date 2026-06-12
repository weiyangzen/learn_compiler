# Research: sources/linux/lib/locking-selftest.c

## Purpose
This file implements the lockdep locking selftest suite. It generates and runs many synthetic locking, IRQ-context, read/write lock, ww_mutex, reclaim, wait-context, local-lock, and subclass-name scenarios to verify lock dependency validation.

## Important APIs/Data Structures
- Global fixture locks include spinlocks, rwlocks, mutexes, rwsems, rtmutexes, ww_mutexes, local locks, and lockdep maps.
- Template macros such as `E`, `E1`, `E2`, `DO_TESTCASE_*`, and the `locking-selftest-*.h` fragments generate families of test functions.
- `reset_locks()` reinitializes locks and lockdep maps between cases.
- `dotest()` runs a testcase, compares actual lockdep result with expected outcome, and updates counters.
- `ww_tests()`, `queued_read_lock_tests()`, `fs_reclaim_tests()`, `wait_context_tests()`, `local_lock_tests()`, and `lockdep_set_subclass_name_test()` cover specialized areas.
- `locking_selftest()` is the public entry point that runs the whole sequence and prints totals.

## Control Flow
- The file defines low-level lock/unlock/IRQ simulation helpers, then repeatedly redefines template macros and includes small headers to instantiate concrete testcase functions.
- `locking_selftest()` resets counters, runs generated testcase groups through `dotest()` wrappers, then runs specialized hand-written tests.
- Each `dotest()` call resets lock state, configures expected failures or lockclass masks, invokes a testcase function, and checks whether lockdep detected the intended dependency problem.
- WW-mutex tests simulate acquire contexts, EDEADLK backoff, stale contexts, and nested locking behavior.
- Context tests use guard macros for hardirq, softirq, RCU, and wait contexts to validate lockdep wait-type constraints.

## Dependencies
- Includes locking primitives (`rwsem`, `mutex`, `ww_mutex`, spin/rw locks), scheduler, interrupt/preempt helpers, debug locks, lockdep internals, local locks, RCU, and many local `locking-selftest-*.h` fragments.
- Depends on CONFIG_LOCKDEP-related instrumentation and optional RT mutex behavior.

## Integration Points
- Runs during kernel lockdep selftest execution, providing regression coverage for the lock validator rather than a normal library API.
- The header fragments in this work item are tightly integrated with this file as template inputs.
- Results feed boot/test logs and help validate changes to locking primitives, lockdep classes, and interrupt-context rules.

## Risks
- Macro generation is dense; a small macro change can silently alter many test functions.
- Expected failures must track intentional lockdep diagnostics, so changes in lockdep policy require careful updates.
- Tests manipulate simulated IRQ/preempt states and lock classes; cleanup bugs can contaminate later cases.
- Configuration-dependent rtmutex or debug-lock behavior can change which tests are compiled or meaningful.

## Test/Build Signals
- Build signal: kernel builds with lockdep selftest enabled and all generated functions compile.
- Runtime signal: `locking_selftest()` reports expected successes/failures without unexpected testcase failures in boot or selftest logs.
