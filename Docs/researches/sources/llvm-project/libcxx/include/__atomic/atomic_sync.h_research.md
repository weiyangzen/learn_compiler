# Research: sources/llvm-project/libcxx/include/__atomic/atomic_sync.h

## Purpose
Implements the generic C++20 atomic wait/notify backend used by `atomic`, `atomic_ref`, and `atomic_flag`.

## Important APIs/Data Structures
Key APIs are exported ABI hooks for old and new sync implementations, native/global-table wait and notify functions, `__atomic_wait_backoff_impl`, `__atomic_wait_unless`, `__atomic_notify_one`, `__atomic_notify_all`, `__cxx_nonatomic_compare_equal`, and `__atomic_wait`. Data structures include waitable traits, contention addresses, `__cxx_contention_t`, and backoff result enums.

## Control Flow
`__atomic_wait` builds a predicate that returns when the loaded value differs from the old value by byte comparison. `__atomic_wait_unless` first polls via `__libcpp_thread_poll_with_backoff`; after a short spin, the backoff implementation either waits natively on the object address or uses a global contention table. Notify chooses the same native/global mechanism or old ABI hooks depending on availability. No-thread builds only spin/poll and notifications are no-ops.

## Dependencies
Depends on atomic waitable traits, contention type, memory order, chrono durations, addressof, thread poll/backoff utilities, decay traits, and `cstring`.

## Integration Points
This is the common wait/notify substrate for all waitable atomic types. It is also an ABI boundary because several wait/notify functions are exported by the libc++ dylib.

## Risks
Availability macros must select ABI-compatible old or new synchronization paths. Lost wakeups are possible if monitor/load/wait ordering is wrong. Byte comparison semantics matter for padding-containing values. No-thread behavior must remain standards-compatible enough for configured builds.

## Test/Build Signals
Tests should cover wait returning on value change, notify_one/all, native and global-table eligible sizes, old/new availability builds, no-thread builds, padding values, and stress tests for missed notifications.
