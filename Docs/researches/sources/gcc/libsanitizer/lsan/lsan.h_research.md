# Research: sources/gcc/libsanitizer/lsan/lsan.h

## Purpose
This is the private umbrella header for standalone LeakSanitizer runtime code. It centralizes stack-trace capture helpers, initialization contracts, and platform-specific header inclusion.

## Important APIs/data structures
- Stack-capture macros: `GET_STACK_TRACE`, `GET_STACK_TRACE_FATAL`, `GET_STACK_TRACE_MALLOC`, and `GET_STACK_TRACE_THREAD`.
- Runtime setup declarations: `InitializeInterceptors`, `ReplaceSystemMalloc`, `LsanOnDeadlySignal`, `InstallAtExitCheckLeaks`, and `InstallAtForkHandler`.
- `ENSURE_LSAN_INITED` guards public entry points against use before runtime initialization.
- Global initialization state: `lsan_inited`, `lsan_init_is_running`, and the exported `__lsan_init()`.

## Control flow
The main encoded flow is defensive initialization. Callers can use `ENSURE_LSAN_INITED` to trigger `__lsan_init()` lazily, but only when initialization is not already in progress. The stack-trace macros also standardize how allocation, fatal, and thread contexts capture call stacks.

## Dependencies
It depends on `lsan_thread.h`, platform headers such as `lsan_posix.h` or `lsan_fuchsia.h`, and sanitizer common flag and stacktrace support.

## Integration points
This header binds together the runtime core in `lsan.cpp`, allocator code in `lsan_allocator.cpp`, and the not-listed interceptor/thread/platform pieces referenced by the declarations.

## Risks
Because several key behaviors are macros, misuse can be subtle. `ENSURE_LSAN_INITED` assumes callers are in a context where recursive initialization would be invalid, and the stack-trace macros assume the surrounding scope is appropriate for constructing a `BufferedStackTrace`.

## Test/build signals
The header clearly separates standalone-LSan concerns from platform-specific support with compile-time includes. Its macros encode important runtime conventions, making it a high-value interface for code review even without standalone tests in this subset.
