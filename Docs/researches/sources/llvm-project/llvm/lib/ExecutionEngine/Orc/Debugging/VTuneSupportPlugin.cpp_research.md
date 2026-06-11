# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/VTuneSupportPlugin.cpp

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/VTuneSupportPlugin.cpp`
- Purpose: Registers callable JITed methods, optionally with source/line tables, with Intel VTune’s JIT API and unregisters them on resource removal.
- Important symbols/configuration: `getMethodBatch` walks callable defined symbols, assigns method metadata, optionally queries DWARF line info, and deduplicates strings into a shared table; `modifyPassConfig` assigns contiguous `MethodID`s and schedules a registration wrapper call; `notifyEmitted` moves pending method ID ranges under the materialization resource key; `notifyRemovingResources` optionally calls `llvm_orc_unregisterVTuneImpl`.
- Dependencies: `DebugInfoSupport`, `DWARFContext`, `ExecutionSession` lookup, `ExecutorProcessControl` wrapper calls, and VTune-specific shared SPS types.
- Integration role: Profiling plugin parallel to perf support, but keyed around VTune method IDs and resource-key lifecycle.
- Risks: `Create` expects both register and unregister symbols in the lookup set; method/source line mapping uses symbol offsets and DWARF queries that may be incomplete; plugin state is shared and mutex-protected across async emission/remove paths.
- Study notes: Compare this with `PerfSupportPlugin` to see two different profiler integrations built on the same JITLink plugin/resource-key model.
