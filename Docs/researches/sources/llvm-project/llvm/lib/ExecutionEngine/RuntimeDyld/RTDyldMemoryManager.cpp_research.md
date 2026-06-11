# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RTDyldMemoryManager.cpp

Source group: `group-006338-be06e308a925`
Grouped report: `Docs/researches/groups/group-006338-be06e308a925_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RTDyldMemoryManager.cpp`
Purpose: provides base memory-manager behavior for MCJIT/RuntimeDyld, especially EH-frame registration and in-process symbol resolution.

Important symbols/configuration:
- Fallback shims for `__register_frame` / `__deregister_frame` dynamically probe runtime libraries when compile-time support is absent.
- `registerEHFramesInProcess` / `deregisterEHFramesInProcess` differ between libunwind/Apple-style per-FDE handling and libgcc/Linux whole-section handling.
- `getSymbolAddressInProcess` hardcodes platform quirks:
  - glibc nonshared symbols like `stat`, `fstat`, `atexit`, `mknod`
  - `__morestack` on glibc x86
  - ARM `__aeabi_*` math helpers on Android/Bionic
  - `__main` redirected to `jit_noop`

Dependencies/integration:
- Uses `sys::DynamicLibrary` for symbol lookup and runtime probing.
- `registerEHFrames` stores frame ranges in `EHFrames`; `deregisterEHFrames` unwinds them later.
- `getPointerToNamedFunction` wraps `getSymbolAddress` and optionally fatal-errors on missing symbols.

Risks:
- Heavily platform-conditional behavior; portability/debugging depends on preprocessor branches.
- In-process resolution assumes host==target; remote JITs must override.
- Several failure paths use `report_fatal_error`, so unresolved externals can terminate the host.

Study notes:
- This is where RuntimeDyld stops being object-format logic and starts depending on host runtime/linker behavior.
- The glibc and TLS/exception handling comments explain historical integration hacks worth preserving.
