# Research: sources/llvm-project/compiler-rt/lib/asan/asan_win_static_runtime_thunk.cpp

## Purpose
`asan_win_static_runtime_thunk.cpp` defines interception thunks for Windows modules statically linked with the C runtime while delegating sanitizer behavior to the ASan runtime DLL.

## Important APIs/Data Structures
- `INTERCEPT_LIBRARY_FUNCTION_ASAN(X)` maps CRT/library functions to `__asan_wrap_X` in the ASan DLL.
- Intercepted functions include common string/memory routines, numeric conversions, `longjmp`, wide-string functions, and SEH handlers.
- x86 special handling stores `real_except_handler4` and defines `intercept_except_handler4()`.
- `__asan_initialize_static_thunk()` performs one-time manual override for `_except_handler4` on x86.

## Control Flow
At link/load time, thunk interception metadata redirects selected CRT calls in the statically linked module to ASan wrapper functions. For x86 `_except_handler4`, initialization manually overrides the function address so the interceptor can call `__asan_handle_no_return()` before delegating to the real handler.

## Dependencies
The file is compiled only under `SANITIZER_STATIC_RUNTIME_THUNK`. It depends on ASan interface/internal headers, ASan init versioning, common thunk section declarations, sanitizer platform interceptor macros, and Windows thunk interception helpers.

## Integration Points
- Called from `asan_win_common_runtime_thunk.cpp` when static runtime thunk initialization runs.
- Bridges statically linked CRT functions to wrappers exported by the ASan DLL.
- Complements `asan_win.cpp` SEH interception for modules that otherwise would keep local CRT implementations.

## Risks
- Interceptor list coverage determines which CRT calls are checked; omitted functions may bypass ASan wrappers.
- `_except_handler4` requires manual handling because stack-cookie state is module-specific.
- The file intentionally avoids `strtol(l)` due to separate CRT `errno`, preserving correct module-local errno semantics.

## Test/Build Signals
- Windows `/MT` ASan DLL tests should exercise string/memory interceptors and SEH unwinding.
- x86 builds should verify `_except_handler4` override succeeds or aborts immediately.
- x64 builds should route `__C_specific_handler` through the thunk list.
