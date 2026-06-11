# Research: sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITEvents/IntelJITEventListener.cpp

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITEvents/IntelJITEventListener.cpp`
- Purpose: VTune/ITT JIT event listener implementation for loaded and unloaded JIT object code.
- Important symbols: `IntelJITEventListener`, `IntelIttnotifyInfo`, `notifyObjectLoaded`, `notifyFreeingObject`, `FunctionDescToIntelJITFormat`, `DILineInfoToIntelJITFormat`, `getBackwardCompatibilityMode`.
- Dependencies/configuration: uses `IntelJITEventsWrapper`, `ittnotify.h`, DWARF debug info, object/symbol size utilities, `RuntimeDyld::LoadedObjectInfo`, and the env var `INTEL_JIT_BACKWARD_COMPATIBILITY`.
- Integration role: two behavior modes. Mode `0` reports whole ELF modules/sections via `__itt_module_*_with_sections`; mode `1` uses older per-method `iJIT_NotifyEvent` notifications with line tables from DWARF.
- Risks: code paths are format-sensitive and mostly ELF-specific in modern mode; backward-compat mode stores object/function bookkeeping keyed by raw addresses and assumes symbol/debug info coherence. There is explicit branching on environment configuration rather than compile-time policy.
- Study notes: this file is more about profiler protocol translation than LLVM JIT internals. The two modes reflect an evolution from function-level notifications to richer binary/section registration.
