# Research: sources/gcc/libsanitizer/asan/asan_globals.cpp

## Purpose
This file manages ASan's global-variable registration, redzone poisoning, dynamic-initialization-order checking, and ODR-violation detection. It is the runtime authority for turning compiler-emitted `__asan_global` metadata into active global-buffer-overflow and init-order instrumentation.

## Important APIs/Data Structures
Key internal structures are `GlobalListNode`, `DynInitGlobal`, and `GlobalRegistrationSite`, along with `ListOfGlobals`, the ODR-indicator map from `GlobalsByIndicator`, and the per-module dynamic-init map from `DynInitGlobals()`. Public/runtime entry points include `GetGlobalsForAddress`, `MaybeDemangleGlobalName`, `PrintGlobalNameIfASCII`, `PrintGlobalLocation`, `__asan_register_globals`, `__asan_unregister_globals`, `__asan_register_image_globals`, `__asan_unregister_image_globals`, `__asan_register_elf_globals`, `__asan_unregister_elf_globals`, `__asan_before_dynamic_init`, `__asan_after_dynamic_init`, and `StopInitOrderChecking`.

## Control Flow
Registration records the caller stack id, validates alignment, optionally checks ODR conflicts, poisons global redzones, inserts globals into global lists, and tracks dynamically initialized globals by module. Unregistration unpoisons the metadata and the global body but intentionally leaves list nodes in place to avoid quadratic removal cost. Dynamic-init checking poisons globals from other modules before a TU's initializer runs, unpoisons the current module's globals, and later unpoisons all dynamic-init globals after initialization completes or before `main` if preinit-array support is available.

## Dependencies
The file depends on poisoning helpers, report and suppression logic, thread-safe mutex/list/map utilities, stack depot for registration-site capture, and symbolization for source location rendering. It also consumes `flags()` for global-reporting level, ODR detection, and init-order policy.

## Integration Points
Global address reporting in `asan_descriptions.cpp` and ODR error rendering in `asan_errors.cpp` depend on the metadata maintained here. Platform-specific registration helpers such as `asan_globals_win.cpp` and `AsanApplyToGlobals` consumers route their discovered global arrays into the registration APIs defined in this file.

## Risks
This code mixes lifetime tracking, poisoning state, and symbol/registration bookkeeping under a shared mutex, so stale nodes or partial registration can lead to confusing diagnostics. Dynamic-init checking is particularly subtle because it relies on module-name identity, ordering of before/after hooks, and optional preinit-array optimization behavior.

## Test/Build Signals
The file emits different levels of debug output under `report_globals` and includes defensive checks for alignment and Windows incremental-linker padding. Its behavior is usually validated by global-buffer-overflow, initialization-order-fiasco, and ODR-violation tests rather than by file-local unit tests.
