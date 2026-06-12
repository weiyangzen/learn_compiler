# Research: sources/gcc/libsanitizer/asan/asan_globals_win.cpp

## Purpose
This file supplies Windows-specific discovery and automatic registration of ASan global metadata for each DLL and EXE. It uses linker sections and CRT initialization hooks so the generic global registration code can run without ELF or Mach-O mechanisms.

## Important APIs/Data Structures
The key data are the sentinel section symbols `__asan_globals_start` and `__asan_globals_end` allocated into `.ASAN$GA` and `.ASAN$GZ`. Helper `call_on_globals` computes the array bounds and calls either `__asan_register_globals` or `__asan_unregister_globals`. The exported CRT hook pointers `__asan_dso_reg_hook` and `__asan_dso_unreg_hook` are placed into `.CRT$XCU` and `.CRT$XTX`.

## Control Flow
At load time, the CRT calls `register_dso_globals`, which walks the `.ASAN` section between the two sentinels and passes the discovered array to the generic global registrar. At unload time, `unregister_dso_globals` performs the inverse. A sanity check ensures the section span is a multiple of `sizeof(__asan_global)` and traps or asserts if it is corrupt.

## Dependencies
This file depends on `asan_interface_internal.h` for the `__asan_global` type and the generic registration functions, plus Windows linker/section semantics. It is compiled only under `SANITIZER_WINDOWS`.

## Integration Points
The actual poisoning, ODR checking, and init-order handling live in `asan_globals.cpp`; this file is only the platform adapter that discovers the per-image metadata block and wires it into the generic runtime hooks.

## Risks
The implementation depends on precise linker ordering of dollar-suffixed section fragments and on the merged `.ASAN` section remaining writable data. Any toolchain change in section padding or ordering could break global discovery before the generic runtime even sees the metadata.

## Test/Build Signals
The `#if SANITIZER_WINDOWS` guard makes this file a Windows-only build signal. Correct behavior is observable through successful global registration in DLL/EXE startup and through the corruption check in `call_on_globals` when section layout is unexpected.
