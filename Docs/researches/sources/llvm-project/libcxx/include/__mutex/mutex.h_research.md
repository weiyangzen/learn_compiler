# Research: sources/llvm-project/libcxx/include/__mutex/mutex.h

## Purpose

Declares `std::mutex` as libc++'s basic non-recursive mutual exclusion primitive.

## Important APIs/data structures

Defines class `mutex` with default constructor, deleted copy operations, destructor, `lock`, `try_lock`, `unlock`, and `native_handle`. The native handle type is a pointer to `__libcpp_mutex_t`.

## Control flow

In normal builds the mutex contains a platform `__libcpp_mutex_t` initialized with `_LIBCPP_MUTEX_INITIALIZER`; member functions delegate to platform threading primitives in the library implementation. Alternate ABI/no-threads configurations adjust destructor behavior through macros.

## Dependencies

Depends on platform support from `__thread/support`, type traits for default-construction assertions, and libc++ ABI macros.

## Integration points

Used by `unique_lock`, `lock_guard`, `synchronized_pool_resource`, call-once internals, and user synchronization APIs exposed through `<mutex>`.

## Risks

The object layout and native handle are ABI-sensitive. Locking semantics must map platform errors consistently, and no-threads builds must preserve compile-time API shape without real synchronization surprises.

## Test/build signals

Build signals include thread-enabled and no-thread libc++ configurations. Runtime signals are mutual exclusion correctness, `try_lock` behavior, native handle availability, and no deadlock/regression in lock wrapper tests.
