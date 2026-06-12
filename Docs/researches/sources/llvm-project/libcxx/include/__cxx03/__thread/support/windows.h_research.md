# Research: sources/llvm-project/libcxx/include/__cxx03/__thread/support/windows.h

## Purpose
Provides libc++ C++03 internal support declarations for `windows` used by adjacent headers in this subset. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `__libcpp_timespec_t`, `__libcpp_mutex_t`, `__libcpp_recursive_mutex_t`, `__libcpp_condvar_t`, `__libcpp_exec_once_flag`, `__libcpp_thread_id`, `__libcpp_thread_t`, `__libcpp_tls_key`, `__libcpp_recursive_mutex_init`, `__libcpp_recursive_mutex_lock`, `__libcpp_recursive_mutex_trylock`, `__libcpp_recursive_mutex_unlock`, `__libcpp_recursive_mutex_destroy`, `__libcpp_mutex_lock`, `__libcpp_mutex_trylock`, `__libcpp_mutex_unlock`, `__libcpp_mutex_destroy`, `__libcpp_condvar_signal`, `__libcpp_condvar_broadcast`, `__libcpp_condvar_wait`, `__libcpp_condvar_timedwait`, `__libcpp_condvar_destroy`, `__libcpp_execute_once`, `__libcpp_thread_id_equal`.

Representative declarations include: `using __libcpp_timespec_t = ::timespec;`; `typedef void* __libcpp_mutex_t;`; `typedef void* __libcpp_recursive_mutex_t[5];`; `typedef void* __libcpp_recursive_mutex_t[6];`; `_LIBCPP_EXPORTED_FROM_ABI int __libcpp_recursive_mutex_init(__libcpp_recursive_mutex_t* __m);`.

Local/preprocessor macros include: `_LIBCPP___CXX03___THREAD_SUPPORT_WINDOWS_H`, `_LIBCPP_MUTEX_INITIALIZER`, `_LIBCPP_CONDVAR_INITIALIZER`, `_LIBCPP_EXEC_ONCE_INITIALIZER`, `_LIBCPP_NULL_THREAD`, `_LIBCPP_TLS_DESTRUCTOR_CC`.

## Control Flow
There is no inline algorithmic flow here; runtime control transfers through exported `__libcpp_*` functions implemented by the Windows support library. Higher-level mutex, condition variable, thread, and TLS classes call these declarations and interpret integer error codes.

## Dependencies
`<__cxx03/__chrono/duration.h>`, `<__cxx03/__config>`, `<__cxx03/ctime>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_EXPORTED_FROM_ABI`.

## Integration Points
Forms the bridge between public thread/condition-variable APIs and the platform support layer. The declarations integrate with chrono durations, mutex/condition-variable internals, TLS cleanup, and `system_error` reporting.

## Risks
ABI/visibility macros make signature or layout changes externally observable; platform error-code handling and TLS cleanup affect resource leaks and termination behavior.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; exports require matching library definitions at link time; best validated by libc++ thread tests covering join/detach, TLS cleanup, sleeps, and platform error paths.
