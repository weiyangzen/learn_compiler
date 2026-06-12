# Research: sources/gcc/libsanitizer/asan/asan_win.cpp

## Purpose
`asan_win.cpp` contains Windows-specific AddressSanitizer runtime support. It exposes initialization-dependent query APIs, installs Structured Exception Handling integration, intercepts Windows thread and exception APIs, manages Windows TSD/TLS behavior, and provides 64-bit shadow-memory demand-commit support.

## Important APIs/data structures
- Exported interface functions:
  - `__asan_should_detect_stack_use_after_return()`
  - `__asan_get_shadow_memory_dynamic_address()`
  - `__asan_unhandled_exception_filter(EXCEPTION_POINTERS *)`
  - `__asan_set_seh_filter()`
- SEH state and helpers:
  - `default_seh_handler`, `user_seh_handler`
  - `SEHHandler(EXCEPTION_POINTERS *)`
  - `InitializePlatformInterceptors()`
- Interceptors:
  - `SetUnhandledExceptionFilter`
  - `RtlRaiseException`
  - `RaiseException`
  - `__C_specific_handler` on Win64
  - `_except_handler3` / `_except_handler4` on Win32
  - `CreateThread`
  - `ExitThread`
- Thread startup bridge:
  - `ThreadStartParams`
  - `asan_thread_start(void *)`
- TSD/TLS support:
  - `tsd_key_inited`
  - `fake_tsd`
  - `IsTlsInitialized()`
  - `AsanTSDInit`, `AsanTSDGet`, `AsanTSDSet`, `PlatformTSDDtor`
- Shadow-demand-commit support:
  - `ShadowExceptionHandler` on `SANITIZER_WINDOWS64`
  - `InitializePlatformExceptionHandlers()`
- Misc platform hooks:
  - `FindDynamicShadowStart()`
  - `IsSystemHeapAddress(uptr)`
  - `FlushUnneededASanShadowMemory(uptr, uptr)`
  - `HandleDlopenInit()`
  - TLS initializer/exit callbacks placed in `.CRT$XL*`

## Control flow
During startup, Windows builds may reach `__asan_init()` via TLS/CRT callback sections before normal constructors. `InitializePlatformInterceptors()` pins the module in memory, installs interception callbacks, and ensures ASan’s exception wrappers run ahead of user/default handlers. `__asan_set_seh_filter()` is also arranged through CRT section ordering so the ASan SEH filter is registered after the CRT installs its own filter.

When Windows thread creation is intercepted, `CreateThread` captures the creator’s stack trace, packages the user start routine and argument into `ThreadStartParams`, creates an `AsanThread`, and substitutes `asan_thread_start` as the thread entry point. That trampoline sets current-thread state, initializes ASan thread metadata, then calls the original start routine. `ExitThread` destroys the current `AsanThread` before delegating.

On Win64, shadow memory may be committed lazily. `ShadowExceptionHandler` handles access violations within the shadow range by committing the touched page with `VirtualAlloc` and resuming execution; non-shadow faults are passed back into normal ASan no-return/reporting logic.

## Dependencies
- Windows headers and Win32 APIs.
- ASan internals: interceptors, mapping, reporting, stack, thread management.
- `sanitizer_common` mutex/libc/win helper layers and function override support.

## Integration points
- `asan_win_common_runtime_thunk.cpp` imports `__asan_should_detect_stack_use_after_return`, `__asan_get_shadow_memory_dynamic_address`, and `__asan_set_seh_filter` from this file for DLL-thunked builds.
- Windows CRT section ordering (`.CRT$XCAB`, `.CRT$XLAB`, `.CRT$XLY`) is essential to early init and cleanup.
- Shadow flushing on Windows64 integrates with compact shadow mapping by releasing page-aligned shadow ranges back to the OS.
- ASan TSD on Windows is implemented with a thread-local placeholder rather than full pthread-style keys.

## Risks
- SEH chaining is delicate: ASan must preserve user/default handlers while still taking first pass at deadly exceptions.
- CRT initialization order differences across MSVC versions are explicitly worked around; toolchain changes can regress initialization unexpectedly.
- The fake TSD implementation ignores the destructor argument in `AsanTSDInit`, relying instead on separate TLS callbacks, which is a platform-specific contract.
- Demand-committing shadow pages in an exception handler assumes faults in shadow are benign and recoverable; wrong range classification would mask real faults.

## Test/build signals
- The file is guarded by `SANITIZER_WINDOWS`, so Windows-only builds and tests are the relevant matrix.
- Successful interception of `CreateThread`, SEH handlers, and `RaiseException` paths is central runtime validation.
- Correct lazy shadow commitment is specifically a Win64 behavior and should be covered by shadow-touch tests on 64-bit Windows.
