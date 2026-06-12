# Research: sources/llvm-project/libcxx/include/__cxx03/__atomic/atomic.h

## Purpose
`atomic.h` defines the C++03 `std::atomic<T>` primary template, pointer specialization, and the C-style free-function atomic API wrappers.

## Important APIs/Data Structures
Core APIs are `atomic<T>`, `atomic<T*>`, `atomic_is_lock_free`, `atomic_init`, store/load/exchange/compare-exchange functions, wait/notify functions, and arithmetic/bitwise fetch operations. `__check_atomic_mandates` enforces trivially copyable value types.

## Control Flow
The primary `atomic<T>` derives from `__atomic_base<T>`, exposing assignment while deleting copy assignment. The pointer specialization adds pointer `fetch_add/sub` and increment/decrement operators. Free functions forward to the corresponding member functions, applying default `seq_cst` orders or explicit orders as provided.

## Dependencies
It depends on `atomic_base`, memory-order checking, low-level `cxx_atomic_impl`, memory-order enums, functional operations, `addressof`, type traits for functions/pointers/trivial copyability, forwarding, `cstddef`, and `cstring`.

## Integration Points
This is the central `<atomic>` facade. It connects standard API names to libc++'s `__atomic_base` and compiler/C11 atomic backend while exposing C compatibility functions required by the standard.

## Risks
Incorrect memory orders are diagnosed through attributes but still require careful caller use. Pointer arithmetic rejects function pointers, and non-trivially-copyable types fail static assertions. Wait/notify availability is gated by sync availability macros.

## Test/Build Signals
Build signals include template instantiation for object and pointer atomics plus free-function overload resolution. Test signals include correct load/store/exchange/CAS behavior, pointer arithmetic scaling, deleted copy operations, invalid type static assertions, and wait/notify availability tests.
