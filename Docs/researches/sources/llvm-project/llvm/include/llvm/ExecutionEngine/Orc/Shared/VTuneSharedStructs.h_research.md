# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/VTuneSharedStructs.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/VTuneSharedStructs.h`
Purpose: defines VTune method metadata tables and SPS serialization for profiler integration. Important symbols/config: `VTuneMethodInfo`, `VTuneMethodBatch`, line/string tables, and `VTuneUnloadedMethodIDs`. Dependencies/integration: paired with target-process VTune wrapper functions to transfer debug/source attribution for JIT code. Risks/study notes: string and method indices are 1-based sentinel-encoded (`0` meaning null/parent), so off-by-one handling in implementations is a likely bug area.
