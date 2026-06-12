# Research: sources/gcc/libstdc++-v3/src/c++11/condition_variable.cc

## Purpose
Implements `std::condition_variable` operations and the `notify_all_at_thread_exit` machinery for threaded libstdc++ builds.

## Important APIs/data structures
- Exported members: constructor, destructor, `wait`, `notify_one`, `notify_all`.
- Internal callback list node type `__at_thread_exit_elt` is consumed via `__at_thread_exit`.
- Anonymous helpers include thread-specific key `key`, `run()` overloads, and `notifier`, which unlocks a mutex and notifies a condition variable during thread exit.

## Control flow
- `wait` delegates to the internal `_M_cond.wait(*__lock.mutex())`.
- `notify_one` and `notify_all` directly forward to the underlying condition variable implementation.
- `__at_thread_exit` lazily initializes a thread-specific key and pushes callbacks onto a per-thread linked list.
- Thread exit or `std::exit` invokes `run`, which drains the list and executes each callback.
- `notify_all_at_thread_exit` allocates a `notifier` object whose destructor unlocks the mutex and wakes waiters.

## Dependencies
- `<condition_variable>`, `<cstdlib>`, and gthread support macros/functions.
- Depends on internal libstdc++ threading primitives such as `__gthread_key_create`, `__gthread_once`, and `__condvar`.

## Integration points
- Built into the C++11 runtime only when `_GLIBCXX_HAS_GTHREADS` is enabled.
- Supports higher-level standard library facilities that rely on thread-exit notifications, such as futures/promises.

## Risks
- Thread-exit callback ordering and lifetime management are subtle; leaks or double-runs would be serious.
- The implementation allocates `notifier` with `new`, so failure handling depends on callers and higher-level contracts.

## Test/build signals
- Listed in `src/c++11/Makefile.am` runtime sources.
- Validation should cover ordinary waits/notifies plus `notify_all_at_thread_exit` behavior under real thread teardown.
