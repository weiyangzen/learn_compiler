# Research: sources/llvm-project/compiler-rt/lib/asan/asan_globals_win.cpp

## Purpose
This Windows-only file wires compiler-emitted ASan global metadata sections into process and DLL initialization and cleanup.

## Important APIs/Data Structures
It declares section sentinels `__asan_globals_start` and `__asan_globals_end` in `.ASAN$GA` and `.ASAN$GZ`, defines `call_on_globals()`, and installs CRT hooks `__asan_dso_reg_hook` and `__asan_dso_unreg_hook`.

## Control Flow
At initialization, `register_dso_globals()` computes the metadata array between the sentinels and calls `__asan_register_globals`. At termination, `unregister_dso_globals()` calls `__asan_unregister_globals`. The helper validates that the byte distance is a multiple of `sizeof(__asan_global)`.

## Dependencies
It includes `asan_interface_internal.h` for `__asan_global` and registration APIs, and is guarded by `SANITIZER_WINDOWS`.

## Integration Points
The linker merges `.ASAN` into `.data`, sorts `$`-suffixed sections, and invokes `.CRT$XCU` and `.CRT$XTX` function pointers. The core implementation lives in `asan_globals.cpp`.

## Risks
Corrupt or misordered section boundaries break global registration. Thunk builds may use `__debugbreak()` instead of `CHECK`. Incremental linker padding is handled later by `asan_globals.cpp`, not here.

## Test/Build Signals
Windows ASan tests for global overflows in EXEs and DLLs validate this path. Build signals include successful section allocation and linker merge behavior.
