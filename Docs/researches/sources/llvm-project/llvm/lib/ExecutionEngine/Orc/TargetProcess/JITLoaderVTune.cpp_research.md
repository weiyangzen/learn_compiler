# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/JITLoaderVTune.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/JITLoaderVTune.cpp`
Purpose: VTune JIT event integration, with full implementation gated by `LLVM_USE_INTEL_JITEVENTS` and unsupported stubs otherwise. Important functions are `registerJITLoaderVTuneRegisterImpl`, `registerJITLoaderVTuneUnregisterImpl`, exported wrappers `llvm_orc_registerVTuneImpl` / `llvm_orc_unregisterVTuneImpl`, plus test harness hooks that fake a VTune environment. Dependencies include Intel JIT API types, shared VTune structs, and a singleton-like `IntelJITEventsWrapper`. Risks/study notes: string-index bounds are checked manually, unload uses method IDs only, and the testing block is mixed into production source, so readers should separate test-only behavior from runtime registration.
