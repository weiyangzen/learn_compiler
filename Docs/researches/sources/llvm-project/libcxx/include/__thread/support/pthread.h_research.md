# Research: sources/llvm-project/libcxx/include/__thread/support/pthread.h

## Purpose

Provides the pthread-backed low-level threading ABI used by libc++ thread, mutex, condition variable, and once abstractions on POSIX platforms.

## Important APIs and Data Structures

- Aliases/typedefs: `__libcpp_timespec_t`, `__libcpp_mutex_t`, `__libcpp_recursive_mutex_t`, `__libcpp_condvar_t`, `__libcpp_exec_once_flag`, `__libcpp_thread_id`, `__libcpp_thread_t`, `__libcpp_tls_key`
- Functions/operators/helpers: `__libcpp_recursive_mutex_init`, `pthread_mutexattr_init`, `pthread_mutexattr_settype`, `pthread_mutexattr_destroy`, `pthread_mutex_init`, `pthread_mutex_destroy`, `__libcpp_recursive_mutex_lock`, `__libcpp_recursive_mutex_trylock`, `__libcpp_recursive_mutex_unlock`, `__libcpp_recursive_mutex_destroy`, `__libcpp_mutex_lock`, `__libcpp_mutex_trylock`, `__libcpp_mutex_unlock`, `__libcpp_mutex_destroy`, `__libcpp_condvar_signal`, `pthread_cond_signal`, `__libcpp_condvar_broadcast`, `__libcpp_condvar_wait`, `__libcpp_condvar_timedwait`, `__libcpp_condvar_destroy`, `__libcpp_execute_once`, `void`, `__libcpp_thread_id_equal`, `__libcpp_thread_id_less`
- Macros/constants: `_LIBCPP_MUTEX_INITIALIZER`, `_LIBCPP_CONDVAR_INITIALIZER`, `_LIBCPP_EXEC_ONCE_INITIALIZER`, `_LIBCPP_NULL_THREAD`, `_LIBCPP_NULL_THREAD`, `_LIBCPP_TLS_DESTRUCTOR_CC`

## Control Flow

The header maps standard-thread operations onto libc++ internal primitives and uses preprocessor gates to select the available backend, standard-version surface, and no-exceptions/no-thread configurations. Inline paths generally validate state, call low-level `__libcpp_*` functions, and translate nonzero platform return codes into system errors. Conditional surface: `_LIBCPP___THREAD_SUPPORT_PTHREAD_H`, `__MVS__`, `__building_module(std)`, `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_LIBC_LLVM_LIBC`, `defined(__MVS__)`, `defined(PTHREAD_NULL)`, `_LIBCPP_LIBC_LLVM_LIBC`, `defined(__MVS__)`, `_LIBCPP_LIBC_LLVM_LIBC`.

## Dependencies

Direct includes are `<__chrono/convert_to_timespec.h>`, `<__chrono/duration.h>`, `<__config>`, `<ctime>`, `<errno.h>`, `<pthread.h>`, `<sched.h>`, `<__support/ibm/nanosleep.h>`, `<math.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___THREAD_SUPPORT_PTHREAD_H`, `__MVS__`, `__building_module(std)`, `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_LIBC_LLVM_LIBC`, `defined(__MVS__)`, `defined(PTHREAD_NULL)`, `_LIBCPP_LIBC_LLVM_LIBC`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated below `std::thread`, mutexes, condition variables, `call_once`, and `this_thread`; the selected backend must match the platform ABI used by the rest of libc++.

## Risks

Thread primitives are sensitive to ABI, cancellation/interruption behavior, native handle lifetime, and errno-to-exception translation. Small changes can deadlock, detach incorrectly, or break timed waits on one backend.

## Test and Build Signals

Build signals include libc++ thread tests across pthread, C11, Windows, external, no-thread, and no-exceptions configurations where supported. Runtime signals include join/detach lifecycle, id comparisons, sleep timing tolerance, stop-token interaction, backend error propagation, and formatter/stream output tests.
