# Research: sources/llvm-project/libcxx/src/atomic.cpp

## Purpose
Implements the out-of-line runtime support behind C++20 atomic wait/notify and contention monitoring.

## Important APIs/Data Structures
Exports `__atomic_wait_native`, `__atomic_notify_one_native`, `__atomic_notify_all_native`, `__cxx_atomic_notify_one/all`, `__libcpp_atomic_monitor`, plus native/global contention state helpers.

## Control Flow
Selects a platform wait/wake backend, maps arbitrary atomic addresses to native or global contention state, waits while observed values match, and wakes one or all blocked waiters.

## Dependencies
Uses futex APIs on Linux/BSD/Fuchsia where available, Windows `WaitOnAddress` APIs, pthread/thread support, atomic support helpers, and platform macros controlling native wait sizes. Direct includes observed in the file include `__thread/timed_backoff_policy.h`, `atomic`, `climits`, `cstddef`, `cstdint`, `cstring`, `functional`, `new`, `thread`, `type_traits`. Notable gates/macros include `_LIBCPP_ABI_ATOMIC_WAIT_NATIVE_BY_SIZE`, `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_CLANG_DIAGNOSTIC_IGNORED`, `_LIBCPP_DIAGNOSTIC_POP`, `_LIBCPP_DIAGNOSTIC_PUSH`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_STD`, `_LIBCPP_EXPORTED_FROM_ABI`, `_LIBCPP_FUTEX`.

## Integration Points
Headers for `atomic::wait`, `atomic::notify_one`, and `atomic::notify_all` call these symbols when out-of-line support is needed.

## Risks
Platform wait primitives have different timeout/error semantics; address hashing and waiter-count bookkeeping can cause lost wakeups if changed incorrectly; native size gates are ABI-sensitive.

## Test/Build Signals
Threaded atomic wait/notify tests, platform build bots, and sanitizer/thread stress tests are the main validation signals.
