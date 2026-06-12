# Research: sources/gcc/libstdc++-v3/include/ext/atomicity.h

## Purpose
This header provides low-level reference-count-style atomic increment/add helpers for libstdc++ internals, with a fast single-thread path and a threaded atomic path.

## Important APIs/Data Structures
- `__is_single_threaded()`: detects whether locking/atomic overhead can be skipped.
- `__exchange_and_add` and `__atomic_add`: target-provided or builtin atomic primitives on `_Atomic_word`.
- `__exchange_and_add_single` and `__atomic_add_single`: plain non-atomic implementations used when single-threaded.
- `__exchange_and_add_dispatch` and `__atomic_add_dispatch`: dispatchers selecting the single-thread or atomic path.
- `_GLIBCXX_READ_MEM_BARRIER` and `_GLIBCXX_WRITE_MEM_BARRIER`: compiler-visible memory barriers.

## Control Flow
- `__is_single_threaded()` first checks whether threads are compiled out, then whether glibc exports `__libc_single_threaded`, and finally falls back to `__gthread_active_p()`.
- If builtin atomics are available, `__exchange_and_add` and `__atomic_add` map to `__atomic_fetch_add` with acquire-release ordering; otherwise they are expected from target-specific support headers.
- The `*_single` helpers deliberately perform arithmetic through an unsigned temporary so signed overflow is well-defined.
- The dispatch helpers branch at runtime: use the plain arithmetic path when the process is effectively single-threaded, otherwise use the atomic path.

## Dependencies
- `<bits/c++config.h>`, `<bits/gthr.h>`, and `<bits/atomic_word.h>`.
- Optional `<sys/single_threaded.h>` on platforms that provide it.
- C++11 `<type_traits>` for `make_unsigned` in newer modes.

## Integration Points
- Commonly used by libstdc++ reference counts and shared internal counters where full `std::atomic` is not used.
- Feeds higher-level threading policies selected in `ext/concurrence.h` and allocator internals such as `mt_allocator`.

## Risks
- The single-thread optimization changes runtime behavior depending on process state; misuse around thread creation boundaries could be subtle.
- Ordering is fixed to acquire-release on builtin atomic updates, which is appropriate for many counters but still a low-level contract that callers must understand.
- The unsigned-arithmetic trick is correct but easy to misread, making maintenance error-prone.

## Test/Build Signals
- Behavior depends on `__GTHREADS`, `_GLIBCXX_ATOMIC_WORD_BUILTINS`, and optional glibc support for `__libc_single_threaded`.
- A useful build signal is whether targets without builtin atomics still provide external `__exchange_and_add`/`__atomic_add`.
- Concurrency tests should cover both actual multithreaded execution and single-thread fast-path execution.
