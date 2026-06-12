# Research: sources/llvm-project/libcxx/include/__cxx03/__atomic/atomic_base.h

## Purpose
`atomic_base.h` implements the shared base class behind `atomic<T>`, with separate behavior for non-integral and integral atomics.

## Important APIs/Data Structures
`__atomic_base<T,false>` provides `is_lock_free`, `store`, `load`, conversion, `exchange`, weak/strong compare-exchange, `wait`, `notify_one`, and `notify_all`. `__atomic_base<T,true>` adds `fetch_add/sub/and/or/xor` and arithmetic/bitwise operators. It also specializes `__atomic_waitable_traits` for wait support.

## Control Flow
Member functions forward directly to `__cxx_atomic_*` backend routines on the contained mutable `__cxx_atomic_impl<T>`. Integral atomics inherit the generic operations and layer fetch operations and operators on top. Wait traits expose atomic load and contention address hooks to `atomic_sync`.

## Dependencies
It depends on atomic wait/sync support, memory-order checking, `cxx_atomic_impl`, lock-free traits, memory-order definitions, `addressof`, integral/same/nothrow type traits, and version macros.

## Integration Points
This file is the implementation spine used by `atomic.h` and `atomic_flag`-adjacent wait machinery. It hides backend differences while preserving the public member API expected by standard atomics.

## Risks
The volatile and non-volatile overloads must stay behaviorally aligned. Invalid memory-order combinations are only diagnostic attributes. Waitable trait specialization must expose the same address the backend notifies on, or wait/notify can miss events.

## Test/Build Signals
Build signals include instantiation for bool, integral, pointer-adjacent, and trivially-copyable non-integral types. Test signals include fetch operator return values, CAS expected-value updates, lock-free queries, memory-order diagnostics, and wait/notify wakeups.
