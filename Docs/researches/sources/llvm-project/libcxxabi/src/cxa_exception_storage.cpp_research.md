# Research: sources/llvm-project/libcxxabi/src/cxa_exception_storage.cpp

## Purpose
Provides per-thread storage for the current caught exception stack and uncaught-exception count.

## Important APIs/Data Structures
Exports `__cxa_get_globals()` and `__cxa_get_globals_fast()`, returning `__cxa_eh_globals*`. Storage strategy varies between a single static object for no-thread builds, C++ `thread_local`, or libc++ thread support TLS keys.

## Control Flow
No-thread builds return a process-global object. With compiler thread-local support, a function-local `static thread_local` object is returned. Otherwise, `__cxa_get_globals_fast` initializes a TLS key once and reads it; `__cxa_get_globals` allocates zeroed storage with fallback allocation and stores it in TLS on first use. TLS destructor frees storage and clears the key.

## Dependencies
Depends on `cxa_exception.h`, libc++ `__thread/support.h`, and in fallback mode `abort_message.h` plus `fallback_malloc.h`.

## Integration Points
Used throughout exception handling and terminate diagnostics. `fast` intentionally can return null before allocation in fallback TLS mode.

## Risks
Fatal TLS errors call `__abort_message` rather than `std::terminate` to avoid recursion. In no-thread builds, exception state is global and not thread-safe by design.

## Test/Build Signals
Threaded exception tests validate isolation. TLS creation/allocation failures abort with explicit diagnostics.
