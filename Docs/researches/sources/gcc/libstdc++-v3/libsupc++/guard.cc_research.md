# Research: sources/gcc/libstdc++-v3/libsupc++/guard.cc

## Purpose
Implements `__cxa_guard_acquire`, `__cxa_guard_release`, and `__cxa_guard_abort` for thread-safe initialization of function-local statics, including mutex/condvar and futex-backed strategies.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_guard_acquire, __cxa_guard_release, __cxa_guard_abort, recursive_init_error. Visible dependencies include <bits/c++config.h>, <cxxabi.h>, <exception>, <new>, <mcfgthread/cxa.h>, <ext/atomicity.h>, <ext/concurrence.h>, <bits/atomic_lockfree_defines.h>, and 3 more, with important configuration macros such as _GLIBCXX_USE_FUTEX, _GLIBCXX_FUTEX_WAIT, _GLIBCXX_FUTEX_WAKE, _GLIBCXX_GUARD_TEST_AND_ACQUIRE, _GLIBCXX_GUARD_SET_AND_RELEASE.

## Control Flow
Acquire first tests whether initialization already finished, then marks progress or blocks according to the available threading backend. Release sets the guard with release ordering and wakes waiters; abort clears the in-progress state and also wakes waiters. The implementation has separate non-threaded, global-lock, condvar, futex, and MCF-specialized paths.

## Dependencies
Direct includes are <bits/c++config.h>, <cxxabi.h>, <exception>, <new>, <mcfgthread/cxa.h>, <ext/atomicity.h>, <ext/concurrence.h>, <bits/atomic_lockfree_defines.h>, and 3 more. This file additionally depends on gthread abstractions, libstdc++ concurrency wrappers, atomic lock-free capability macros, and optionally Linux futex syscalls.

## Integration Points
The implementation plugs directly into compiler-generated runtime hooks such as local static initialization, TLS destructor registration, or virtual-call failure handling.

## Risks
The dominant risks are races, missed wakeups, recursive-initialization corner cases, and backend-specific deadlocks. Because this code runs during local static initialization, failures are often nondeterministic and hard to reproduce.

## Test/Build Signals
Key tests create function-local statics from multiple threads, provoke recursive initialization, and verify that waiting threads wake correctly after successful initialization and after abort paths.
