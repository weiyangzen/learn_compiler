# Research: sources/gcc/libsanitizer/asan/asan_win_dynamic_runtime_thunk.cpp

## Purpose
`asan_win_dynamic_runtime_thunk.cpp` adds dynamic-CRT-specific Windows thunk behavior for ASan. Its main job is to ensure ASan global unregistration still happens in DLLs and executables linked against the dynamic MSVC CRT, where normal terminator execution is incomplete.

## Important APIs/data structures
- Enabled under `SANITIZER_DYNAMIC_RUNTIME_THUNK`.
- Imported CRT functions:
  - `atexit(void (__cdecl *)(void))`
  - `_initterm(void *a, void *b)`
- Section sentinel symbols:
  - `before_global_dtors` in `.CRT$XTW`
  - `after_global_dtors` in `.CRT$XTY`
- Helpers:
  - `UnregisterGlobals()`
  - `ScheduleUnregisterGlobals()`
- Early initializer symbol:
  - `__asan_schedule_unregister_globals` in `.CRT$XID`

## Control flow
At module initialization time, the function pointer placed in `.CRT$XID` runs `ScheduleUnregisterGlobals()`, which registers `UnregisterGlobals()` with `atexit()`. When process or DLL termination occurs, `UnregisterGlobals()` calls `_initterm()` over the narrow `.CRT$XTW` to `.CRT$XTY` range, which is intended to contain the LLVM `global_dtors` entries that ultimately call `__asan_unregister_globals`.

This compensates for the dynamic CRT’s failure to reliably run the relevant C/C++ terminators on unload/exit, preserving ASan global metadata cleanup.

## Dependencies
- Windows APIs and CRT behavior.
- `asan_win_common_runtime_thunk.h` for section declarations.
- `sanitizer_common/sanitizer_win_defs.h` for `WIN_FORCE_LINK`.

## Integration points
- Complements the common thunk initialization logic with dynamic-CRT-specific teardown behavior.
- Relies on LLVM/ASan global destructor placement inside the `.CRT$XT*` range.
- Uses `WIN_FORCE_LINK` so the scheduling symbol is not dropped by the linker.

## Risks
- The workaround depends on precise CRT subsection ordering and on LLVM global destructors residing in the expected interval.
- The file comment is explicit that this is a workaround for runtime behavior (`PR22545`); future CRT changes may invalidate the assumptions.
- Running only a subset of C terminators is intentionally narrow but could miss edge cases if destructor placement changes.

## Test/build signals
- Dynamic CRT Windows builds that create and unload ASan-instrumented DLLs are the key validation environment.
- Correct execution of `__asan_unregister_globals` at shutdown is the runtime signal this file exists to preserve.
