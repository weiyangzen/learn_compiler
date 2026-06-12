# Research: sources/gcc/libitm/config/posix/rwlock.cc

## Purpose
Implements the portable pthread-based `gtm_rwlock` used on non-Linux or otherwise non-futex configurations. It provides the same serial-vs-active transaction exclusion semantics as the Linux version but with mutexes and condition variables.

## Important APIs/Data Structures
Defines the constructor, destructor, `read_lock`, `read_unlock`, `write_lock_generic`, `write_lock`, `write_unlock`, `write_upgrade`, and `write_upgrade_finish`. The implementation uses `summary` bit flags, `htm_fastpath`, a mutex, three condition variables, and counters `a_readers`, `w_readers`, and `w_writers`.

## Control Flow
Readers publish intent in per-thread `shared_state`, take a fast path if no writer bits are present, or fall back to the mutex/condition-variable slow path. Writers wait for active writers, set the active-writer bit, scan registered threads for active readers, optionally retry upgrades using `snapshot_most_recent()`, and coordinate wake-ups through `c_writers`, `c_readers`, and `c_confirmed_writers` before unlocking.

## Dependencies
Includes `libitm_i.h` and depends on `pthread` primitives, `gtm_thread::list_of_threads`, and dispatch logic exposed by `abi_disp()`. It implements the interface declared in `config/posix/rwlock.h`.

## Integration Points
This file is the fallback serial-lock implementation used by `beginend.cc` on configurations that do not use the Linux futex lock. It must preserve the same semantics for HTM fast-path gating and upgrade failure as the Linux implementation.

## Risks
The wake-up protocol is complex because readers clear their flags outside the mutex and writers only observe upper/lower bounds on active readers. As with the Linux version, regressions tend to surface as rare deadlocks or fairness issues rather than immediate crashes.

## Test/Build Signals
Portable multi-threaded contention tests are the main signal, especially on non-Linux platforms. Build issues usually come from pthread configuration or layout mismatches with the header’s assumptions.
