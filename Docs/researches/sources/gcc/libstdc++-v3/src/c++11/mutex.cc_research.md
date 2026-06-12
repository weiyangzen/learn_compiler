# Research: sources/gcc/libstdc++-v3/src/c++11/mutex.cc

## Purpose
This file implements the `std::call_once` support helpers used by libstdc++ when thread support is enabled. It covers both TLS-capable and non-TLS fallback paths.

## Important APIs/Data Structures
With TLS, the key globals are `__once_callable`, `__once_call`, optional accessors `__get_once_callable` and `__get_once_call`, and the C entrypoint `__once_proxy()`. Without TLS, the file instantiates `function<void()>`, maintains global `__once_functor` and lock state, and defines `__get_once_mutex`, `__set_once_functor_lock_ptr`, `__get_once_functor_lock`, and a different `__once_proxy()`.

## Control Flow
In the TLS path, callers stash a callable pointer and function entry in thread-local storage, and `__once_proxy()` simply invokes `__once_call()`. In the fallback path, `pthread_once` runs `__once_proxy()` while a global mutex is held; the function moves the stored functor out, unlocks either the caller-supplied or global lock, and only then executes the callable.

## Dependencies
The file includes `<mutex>` and compiles only when `_GLIBCXX_HAS_GTHREADS` is set. The non-TLS path depends on `std::function`, `unique_lock<mutex>`, and ABI-compatibility support for old and new lock-pointer conventions.

## Integration Points
This code underpins `std::call_once` behavior and interacts directly with pthread once semantics. It is part of the core synchronization substrate used by other one-time initialization code in the library.

## Risks
The fallback path is delicate because it coordinates global mutable state, lock ownership, and ABI compatibility with older binaries. Incorrect unlock ordering would deadlock or execute the once body while still holding the global mutex.

## Test/Build Signals
Multithreaded tests for `call_once` on TLS and non-TLS configurations are the main validation. ABI compatibility around the old lock-access interface is also important for older consumers.
