# Research: sources/gcc/libstdc++-v3/src/c++11/shared_ptr.cc

## Purpose
This file provides a few out-of-line support pieces for smart pointers, most notably the mutex-pool implementation used to serialize certain `shared_ptr` operations when threads are active.

## Important APIs/Data Structures
In `__gnu_internal` it defines `get_mutex(unsigned char)`, which materializes a static array of pooled mutexes. In `std` it defines `bad_weak_ptr::~bad_weak_ptr`, `bad_weak_ptr::what()`, and under `__GTHREADS` the `_Sp_locker` constructors/destructor plus `_Sp_make_shared_tag::_S_eq`.

## Control Flow
`get_mutex` placement-news an array of mutexes into aligned static storage and returns the requested slot. `_Sp_locker` hashes one or two addresses to pool indices, locks them in ascending order to avoid deadlock, and later unlocks them in the destructor; `_S_eq` either compares RTTI against `typeid(_Sp_make_shared_tag)` or returns false when RTTI is unavailable.

## Dependencies
The file includes `<memory>` and `mutex_pool.h`, and uses `_Hash_impl::hash`, `__gthread_active_p()`, `__GTHREADS`, and optional cache-line alignment macros. It relies on `__gnu_cxx::__mutex` and the smart-pointer internals declared in the headers.

## Integration Points
This code is used by shared-pointer atomic/locking paths and by weak-pointer error reporting. The mutex pool implementation is also shared with debug-mode code through `mutex_pool.h`.

## Risks
The mutex-pool approach reduces but does not eliminate contention, so unrelated addresses can still serialize on the same lock. Lock-order correctness is crucial for the two-pointer constructor because reversing it would introduce deadlocks under concurrent ownership operations.

## Test/Build Signals
Important signals include `bad_weak_ptr` throwing behavior, multithreaded shared-pointer operations that require `_Sp_locker`, and reuse of the mutex pool from other components. RTTI-disabled builds change `_S_eq` behavior and should be covered separately.
