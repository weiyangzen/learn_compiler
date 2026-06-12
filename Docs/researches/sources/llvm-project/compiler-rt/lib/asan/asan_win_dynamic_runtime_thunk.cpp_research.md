# Research: sources/llvm-project/compiler-rt/lib/asan/asan_win_dynamic_runtime_thunk.cpp

## Purpose
`asan_win_dynamic_runtime_thunk.cpp` adds Windows dynamic-CRT thunk support for unregistering ASan globals when modules unload or process exit runs under the `/MD` CRT.

## Important APIs/Data Structures
- CRT terminator sentinels `before_global_dtors` and `after_global_dtors` are placed in `.CRT$XTW` and `.CRT$XTY`.
- `UnregisterGlobals()` calls `_initterm()` over that terminator range.
- `ScheduleUnregisterGlobals()` registers `UnregisterGlobals()` with `atexit()`.
- `__asan_schedule_unregister_globals` is placed in `.CRT$XID`.

## Control Flow
During early C initialization after `atexit()` is ready, the thunk schedules `UnregisterGlobals()` with `atexit()`. At exit or DLL unload, that function runs the narrow CRT terminator range where LLVM's ASan global destructor callbacks are expected, causing `__asan_unregister_globals` to run despite MD CRT behavior.

## Dependencies
The file is compiled only under `SANITIZER_DYNAMIC_RUNTIME_THUNK`. It depends on Windows headers, common thunk section declarations, sanitizer Windows definitions, and CRT `atexit`/`_initterm`.

## Integration Points
- Complements the common runtime thunk for modules linked against the ASan DLL and dynamic CRT.
- Works around missing normal C/C++ terminator execution for LLVM global destructors in this configuration.
- Relies on LLVM global dtors being placed between `.CRT$XTW` and `.CRT$XTY`.

## Risks
- The workaround assumes only the ASan-relevant global destructor range is executed; unrelated terminators in that interval could be affected.
- If CRT section placement changes, globals may not unregister, causing stale global metadata.

## Test/Build Signals
- Windows `/MD` ASan DLL tests should load/unload instrumented DLLs and verify globals are unregistered.
- Exit-order tests should confirm C++ global destructors still precede the scheduled unregister call as intended.
- Build output should retain `__asan_schedule_unregister_globals` through `WIN_FORCE_LINK`.
