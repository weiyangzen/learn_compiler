# Research: sources/llvm-project/libcxx/src/call_once.cpp

## Purpose
Implements the out-of-line core of `std::call_once` using libc++ mutex/condition-variable/thread primitives.

## Important APIs/Data Structures
Defines `std::__call_once(volatile once_flag::_State_type&, void*, void (*)(void*))` and internal global once mutex/condition variable state.

## Control Flow
Fast-path checks the once flag; contending callers lock the global state, wait while another caller executes, run the supplied function under an exception guard, then publish complete state and wake waiters.

## Dependencies
Depends on `once_flag`, libc++ thread support, exception guards, and atomic support; compiled when threads are enabled. Direct includes observed in the file include `__config`, `__mutex/once_flag.h`, `__utility/exception_guard.h`, `__thread/support.h`, `include/atomic_support.h`. Notable gates/macros include `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_CONDVAR_INITIALIZER`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_STD`, `_LIBCPP_HAS_THREADS`, `_LIBCPP_MUTEX_INITIALIZER`.

## Integration Points
Headers route `std::call_once` template calls to this ABI function after packaging callable state.

## Risks
Exception handling must reset the flag and wake waiters; global synchronization can deadlock if state transitions change; no-thread configurations have different behavior.

## Test/Build Signals
Thread tests for call_once, exception retry behavior, and concurrent stress tests validate it.
