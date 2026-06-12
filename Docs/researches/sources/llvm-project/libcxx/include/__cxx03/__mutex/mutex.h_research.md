# Research: sources/llvm-project/libcxx/include/__cxx03/__mutex/mutex.h

## Purpose
Declares libc++ mutex primitives and native-handle access for C++03-compatible threading support.

## Important APIs/Data Structures
`mutex` exposes a default constructor, deleted copy operations, conditional trivial or out-of-line destructor, `lock`, `try_lock`, `unlock`, `native_handle_type`, and `native_handle()`.

## Control Flow
When threads are enabled, the class stores a `__libcpp_mutex_t` initialized with `_LIBCPP_MUTEX_INITIALIZER`. Locking functions are declared with thread-safety annotations and delegate to the platform support implementation; `native_handle()` returns the address of the stored native mutex.

## Dependencies
Depends on libc++ configuration, `__thread/support.h` for `__libcpp_mutex_t` and initializer macros, and `is_nothrow_constructible` for the static assertion.

## Integration Points
Forms the base lockable type consumed by `lock_guard`, `unique_lock`, condition variables, and user `<mutex>` code.

## Risks
The whole declaration is omitted in no-thread builds. Native handle layout and destruction behavior are ABI/platform-sensitive. Unlocking from the wrong thread or destroying a locked mutex remains caller misuse.

## Test/Build Signals
Build signals are successful threaded declarations and the nothrow default-construction static assertion. Test signals include basic lock/try_lock/unlock, native handle availability, contention behavior, no-thread gating, and ABI size/layout checks.
