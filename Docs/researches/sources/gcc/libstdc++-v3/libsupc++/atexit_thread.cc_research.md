# Research: sources/gcc/libstdc++-v3/libsupc++/atexit_thread.cc

## Purpose
Implements `__cxa_thread_atexit` support for thread-local object destruction. It prefers platform-provided hooks when available and otherwise maintains a per-thread cleanup stack so TLS destructors still run at thread exit and process exit.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_thread_atexit, __cxa_thread_atexit_impl. Visible dependencies include <cxxabi.h>, <cstdlib>, <new>, "bits/gthr.h", <mcfgthread/cxa.h>, <windows.h>, with important configuration macros such as WIN32_LEAN_AND_MEAN, _GLIBCXX_CDTOR_CALLABI. The central local data structure is `elt`, a singly linked cleanup node holding the destructor pointer, object pointer, next link, and on Windows an `HMODULE` reference used to pin the DLL until cleanup completes.

## Control Flow
The entry point first chooses the best backend: MCF thread support, a libc-provided `__cxa_thread_atexit`, or the local fallback list. In the fallback path it initializes thread-specific storage once, prepends a freshly allocated `elt`, and later drains the stack in LIFO order through `run()` when the thread exits or when `std::atexit` fires for the non-threaded case.

## Dependencies
Direct includes are <cxxabi.h>, <cstdlib>, <new>, "bits/gthr.h", <mcfgthread/cxa.h>, <windows.h>. The implementation depends on `bits/gthr.h` for thread-local key management and can optionally route to `mcfgthread` or Win32 `FreeLibrary` support.

## Integration Points
The implementation plugs directly into compiler-generated runtime hooks such as local static initialization, TLS destructor registration, or virtual-call failure handling.

## Risks
Key risks are destructor ordering differences versus platform-native TLS teardown, allocation failure while queuing a destructor, and backend-specific lifetime issues such as the Win32 DLL pin/unpin logic.

## Test/Build Signals
Build confidence comes from successful `libsupc++` linkage on threaded targets. Runtime coverage should create thread-local objects with destructors, exit both worker threads and the process, and confirm destructor order and one-time cleanup registration.
