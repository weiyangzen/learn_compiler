# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/JITLoaderPerf.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/JITLoaderPerf.h`
Purpose: declares perf registration wrapper entrypoints for profiler support. Important symbols/config: `llvm_orc_registerJITLoaderPerfImpl`, `...Start`, and `...End`. Dependencies/integration: these are called via ORC wrapper-function infrastructure, likely with `PerfSharedStructs` payloads. Risks/study notes: declarations only; ordering between start/impl/end wrappers is likely protocol-sensitive and worth tracing in definitions.
