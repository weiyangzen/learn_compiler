# Research: sources/gcc/libsanitizer/asan/asan_win_static_runtime_thunk.cpp

## Purpose
`asan_win_static_runtime_thunk.cpp` defines the Windows static-CRT thunk layer that redirects a large set of CRT/library calls from instrumented modules into ASan DLL wrappers. It exists to support `/MT`-style builds that still use the shared ASan runtime.

## Important APIs/data structures
- Enabled under `SANITIZER_STATIC_RUNTIME_THUNK`.
- Macro `INTERCEPT_LIBRARY_FUNCTION_ASAN(X)` builds wrappers targeting `__asan_wrap_<name>`.
- Intercepted library functions include string/memory routines, numeric conversions, wide-string routines, `longjmp`, and platform exception handlers.
- Win32-specific special case:
  - `real_except_handler4`
  - `intercept_except_handler4(...)`
- Initialization entry point: `extern "C" void __asan_initialize_static_thunk()`.

## Control flow
Most functions are intercepted declaratively with `INTERCEPT_LIBRARY_FUNCTION_ASAN`, which uses sanitizer thunk interception helpers to redirect local symbol references to ASan wrapper implementations in the runtime DLL. On Win32, `_except_handler4` cannot use the generic interception macro because it validates a module-local GS cookie, so the file manually overrides the function address in `__asan_initialize_static_thunk()`. That initializer aborts if the override fails.

The result is that statically CRT-linked modules still route sensitive libc/exception operations through ASan’s instrumented wrappers even though the main sanitizer runtime remains in a DLL.

## Dependencies
- `asan_init_version.h`, `asan_interface_internal.h`
- `asan_win_common_runtime_thunk.h`
- `sanitizer_common/sanitizer_platform_interceptors.h`
- `sanitizer_common/sanitizer_win_defs.h`
- `sanitizer_common/sanitizer_win_thunk_interception.h`

## Integration points
- Called from `asan_win_common_runtime_thunk.cpp` during thunk initialization when static runtime thunking is enabled.
- The chosen function list mirrors APIs where ASan needs visibility into memory accesses or control-flow effects.
- Exception-handler interception ties this file to the Windows no-return handling path in `asan_win.cpp`.

## Risks
- The intercepted API list is manual; omissions create blind spots in static-CRT modules.
- The comment explicitly excludes `strtol`/`strtoll` because `errno` lives in different CRT instances, highlighting how mixed-CRT state can make otherwise obvious intercepts incorrect.
- The Win32 `_except_handler4` override is low-level and brittle because it must preserve module-specific GS cookie behavior.

## Test/build signals
- Static CRT Windows builds using ASan DLL thunking are the primary target.
- Successful interception of common CRT memory/string functions and exception handlers is the practical runtime signal.
- The manual abort on failed `_except_handler4` override ensures misconfiguration is caught immediately in affected builds.
