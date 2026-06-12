# Research: sources/gcc/libsanitizer/asan/asan_win_common_runtime_thunk.cpp

## Purpose
`asan_win_common_runtime_thunk.cpp` implements the common parts of the Windows ASan thunk layer used by both dynamic and static CRT-linkage modes. Its job is to make application modules cooperate correctly with the ASan runtime DLL when the default import library is insufficient.

## Important APIs/data structures
- Weak interface registration through `asan_interface.inc` with:
  - `INTERFACE_FUNCTION(Name)`
  - `INTERFACE_WEAK_FUNCTION(Name) REGISTER_WEAK_FUNCTION(Name)`
- Cloned imported state:
  - `__asan_option_detect_stack_use_after_return`
  - `__asan_shadow_memory_dynamic_address`
  - import helpers `__asan_should_detect_stack_use_after_return()` and `__asan_get_shadow_memory_dynamic_address()`
  - `__asan_initialize_cloned_variables()`
- Thunk init path:
  - `asan_thunk_init()`
  - TLS/C init callbacks `__asan_thunk_init` in `.CRT$XIB` and `__asan_tls_init` in `.CRT$XLAB`
- SEH hook setup:
  - imported `__asan_set_seh_filter()`
  - `SetSEHFilter()`
  - `__asan_seh_interceptor` in `.CRT$XCAB`

## Control flow
When an instrumented Windows module loads, early CRT/TLS section callbacks call `asan_thunk_init()`. That function clones runtime variables out of the ASan DLL into local module symbols so object files can reference ordinary names instead of `__imp_` imports. In static-runtime-thunk builds it also calls `__asan_initialize_static_thunk()` to finish static interception setup.

Separately, another early C++ initializer invokes `__asan_set_seh_filter()` so each module installs ASan’s SEH filter after CRT setup. The file also registers weak interface symbols from `asan_interface.inc`, allowing the module to resolve ASan entry points against the DLL with weak-alias semantics.

## Dependencies
- Enabled only when `SANITIZER_DYNAMIC_RUNTIME_THUNK` or `SANITIZER_STATIC_RUNTIME_THUNK` is defined.
- Windows APIs and sanitizer Windows thunk-interception support.
- `asan_win_common_runtime_thunk.h` for section declarations and static-thunk prototype.
- `asan_interface.inc` for the list of weakly imported runtime entry points.

## Integration points
- Bridges application modules to the ASan runtime DLL across both `/MD` and `/MT`-style Windows builds.
- Shares cloned variables with compiler-instrumented object files that expect ordinary global symbols.
- Invokes `__asan_initialize_static_thunk()` from `asan_win_static_runtime_thunk.cpp` when the static CRT thunk mode is in use.

## Risks
- The cloned-variable scheme exists to avoid Windows `dllimport` name rewriting; if new mutable runtime globals are added and not cloned here, mixed-runtime builds can misbehave.
- Correctness depends on very early initialization through named CRT sections, which is fragile across linkers and toolchains.
- Weak function registration must stay synchronized with the runtime interface list in `asan_interface.inc`.

## Test/build signals
- Successful mixed-module Windows builds using the thunk library are the core build signal.
- The file comments call out initialization-before-constructors as a hard requirement, so startup-order regression tests are especially relevant.
