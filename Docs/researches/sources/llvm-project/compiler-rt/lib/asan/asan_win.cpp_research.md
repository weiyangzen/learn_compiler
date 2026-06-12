# Research: sources/llvm-project/compiler-rt/lib/asan/asan_win.cpp

## Purpose
`asan_win.cpp` implements Windows-specific ASan runtime behavior: exported DLL queries, SEH and exception interception, `CreateThread`/`ExitThread` interception, TSD emulation, dynamic shadow mapping, vectored shadow-page commitment, and CRT initializer hooks.

## Important APIs/Data Structures
- Exported query functions: `__asan_should_detect_stack_use_after_return()` and `__asan_get_shadow_memory_dynamic_address()`.
- SEH state uses `default_seh_handler` and `user_seh_handler`.
- Interceptors cover `SetUnhandledExceptionFilter`, `RaiseException`/`RtlRaiseException`, SEH personality handlers, `CreateThread`, and `ExitThread`.
- `ThreadStartParams` stores the user start routine and argument for intercepted thread creation.
- TSD uses `__declspec(thread) void *fake_tsd` and TEB inspection through `IsTlsInitialized()`.
- Win64 shadow demand paging uses `ShadowExceptionHandler()`.

## Control Flow
Platform interceptor initialization pins the ASan module and installs Windows API/SEH interceptors. `CreateThread` captures a stack, creates an `AsanThread`, and starts the real thread at `asan_thread_start()`, which sets current thread state before calling the user routine. Exception paths call `__asan_handle_no_return()` before raising/dispatching exceptions and report handled deadly exceptions through ASan. On Win64, access violations inside shadow memory commit the touched page and continue execution.

## Dependencies
The file depends on Windows headers, ASan interceptors/internal mapping/report/stack/thread APIs, sanitizer Windows helpers, sanitizer mutex/libc utilities, and CRT section pragmas.

## Integration Points
- `asan_rtl.cpp` calls Windows platform hooks for interceptors, exception handlers, dynamic shadow start, and TSD.
- Runtime thunks call exported query and SEH setup functions from instrumented modules.
- Windows CRT initializer sections invoke `__asan_init()`, `__asan_set_seh_filter()`, and thread detach cleanup.

## Risks
- Windows TLS may be unavailable during early startup, so `AsanTSDGet()` must check TEB TLS initialization.
- SEH filter installation must happen after CRT handlers are installed or ASan reports can be bypassed.
- Win64 shadow on-demand commitment only handles access violations inside shadow; other exceptions must propagate.
- `CreateThread` detach semantics are approximate, as noted by the FIXME.

## Test/Build Signals
- Tests should cover `/MD` and `/MT`, x86 and x64 SEH handler paths, intercepted thread lifecycle, shadow-page demand commit on Win64, and user unhandled exception filters.
- Runtime thunk tests should validate cloned shadow/detect-stack globals match DLL exports.
- Windows builds should confirm CRT section initializers are retained and ordered correctly.
