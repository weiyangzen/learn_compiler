# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Debugging/VTuneSupportPlugin.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Debugging/VTuneSupportPlugin.h`
Defines `VTuneSupportPlugin`, which registers/unregisters JIT methods with Intel VTune and tracks per-materialization method-id ranges keyed by `MaterializationResponsibility` and `ResourceKey`. Dependencies include dense containers, SPS utilities, shared VTune structs, ORC core/object-linking, and executor addresses; integration role is profiler visibility for VTune with optional debug-info emission. The main risks are bookkeeping correctness across `notifyEmitted` / `notifyFailed` / resource transfer/removal and maintaining thread safety under `PluginMutex`.
