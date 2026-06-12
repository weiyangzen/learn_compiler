# Research: sources/gcc/libgomp/config/linux/lock.c

## Purpose
This file implements Linux-specific OpenMP lock exports, reusing the generic mutex-based lock code and adding the older OpenMP 2.5 nested-lock ABI handling.

## Important APIs/Data Structures
It includes `../../lock.c` for the standard lock logic, defines `gomp_tid()` helpers, and implements `gomp_init_nest_lock_25`, `gomp_set_nest_lock_25`, `gomp_unset_nest_lock_25`, and `gomp_test_nest_lock_25` around `omp_nest_lock_25_t`. It also emits either symbol-versioning aliases or plain `ialias` exports.

## Control Flow
Non-nested locks are entirely delegated to the generic implementation. The 2.5 nested-lock path compares the caller's thread id against `lock->owner`, acquires ownership with compare-exchange when free, increments recursion depth for reentrant acquisition, and uses futex-backed waiting when another thread owns the lock.

## Dependencies
It depends on `wait.h`, `../../lock.c`, `SYS_gettid`, TLS availability macros, and libgomp symbol-versioning infrastructure.

## Integration Points
This file is the Linux ABI bridge between internal mutex-based locking and the public OpenMP lock symbols, especially for compatibility with multiple OpenMP versions.

## Risks
Thread-id acquisition differs by TLS/LP64 configuration, so subtle platform assumptions live here. The comments also acknowledge missing validation in `gomp_unset_nest_lock_25`, meaning misuse by callers is not strongly diagnosed.

## Test/Build Signals
Signals include correct interoperability with OpenMP 2.5 and 3.0 lock ABIs, proper nested recursion counts, and functioning futex-based handoff under contention.
