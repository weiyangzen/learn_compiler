# Research: sources/llvm-project/libcxxabi/src/cxa_thread_atexit.cpp

## Purpose

`cxa_thread_atexit.cpp` implements `__cxa_thread_atexit` for Linux and Fuchsia. The function registers destructors for objects with thread storage duration so they run when a thread exits.

When the C library provides `__cxa_thread_atexit_impl`, this file delegates to it. Otherwise it supplies a fallback based on libc++ thread-local storage keys and a per-thread linked list of destructor callbacks.

## Important APIs/Data Structures

- `using Dtor = void (*)(void*)`: destructor callback signature.
- `__cxa_thread_atexit_impl(Dtor, void*, void*)`: optional C library implementation, declared weak unless build configuration says it is always available.
- `__cxa_thread_atexit(Dtor dtor, void* obj, void* dso_symbol)`: exported Linux/Fuchsia registration function.
- `DtorList`: fallback linked-list node containing `dtor`, `obj`, and `next`.
- `__thread DtorList* dtors`: per-thread destructor stack.
- `__thread bool dtors_alive`: records whether this thread has installed the TLS trigger.
- `std::__libcpp_tls_key dtors_key`: TLS key whose destructor runs `run_dtors`.
- `DtorsManager`: creates the TLS key and runs main-thread destructors from its destructor.

## Control Flow

If `HAVE___CXA_THREAD_ATEXIT_IMPL` is defined, `__cxa_thread_atexit` directly forwards the destructor, object pointer, and DSO symbol to the C library implementation.

Without that build-time guarantee, it first checks whether the weak `__cxa_thread_atexit_impl` symbol is present at runtime and delegates when possible. If not, it initializes a static `DtorsManager`, ensures the current thread has a non-null TLS value for `dtors_key`, allocates a `DtorList` node, and pushes it onto the per-thread list.

When the TLS key destructor runs, `run_dtors` pops nodes in LIFO order, calls each destructor with its object pointer, frees each node, and marks the thread's destructor list inactive.

The `DtorsManager` destructor explicitly calls `run_dtors` for the main thread because TLS-key destructors do not run for threads that call `exit()` or return from `main()`.

## Dependencies

- `abort_message.h` provides `__abort_message` for fatal TLS-key creation failure.
- `cxxabi.h` provides ABI visibility and declarations.
- `<__thread/support.h>` provides `std::__libcpp_tls_key`, `std::__libcpp_tls_create`, and `std::__libcpp_tls_set`.
- `<stdlib.h>` provides `malloc` and `free`.
- `_LIBCXXABI_HAS_NO_THREADS`, `__ELF__`, and `_LIBCXXABI_LINK_PTHREAD_LIB` affect threading and pthread linkage.

## Integration Points

The compiler and runtime use `__cxa_thread_atexit` for `thread_local` destructors. The `dso_symbol` parameter is significant when a platform C library can associate destructors with shared-library lifetime.

The fallback integrates with libc++'s portable TLS abstraction rather than directly using pthread APIs. It also uses local static initialization, which relies on libc++abi guard support and registers the manager's destructor through normal process-exit machinery.

## Risks

- The fallback ignores `dso_symbol`, so a shared object can be unloaded before its thread-local destructors run.
- Main-thread destructor ordering is later than the ideal ABI ordering because fallback cleanup happens in a static object's destructor.
- Non-main thread destructors run on the first TLS-key destructor iteration, which can affect ordering relative to APIs that expect later thread-exit notification.
- If destructors are registered after non-thread-local global destructors begin, the fallback intentionally does not guarantee they run.
- Allocation or TLS setup failure returns `-1`; callers must handle registration failure.

## Test/Build Signals

Build signals include configurations with and without `HAVE___CXA_THREAD_ATEXIT_IMPL`, weak-symbol support, Linux/Fuchsia targets, and threaded builds that require pthread linkage.

Runtime tests should verify LIFO destructor order, per-thread isolation, main-thread cleanup at process exit, fallback behavior when the C library implementation is absent, and `-1` behavior for allocation or TLS setup failure.

DSO unload ordering is a known fallback limitation and should be covered by platform tests that distinguish native `__cxa_thread_atexit_impl` from the fallback.
