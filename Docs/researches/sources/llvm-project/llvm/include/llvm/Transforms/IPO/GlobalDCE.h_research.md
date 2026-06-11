# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/GlobalDCE.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/GlobalDCE.h`
- Purpose: aggressive global dead-code elimination for unreachable internal globals, including recursive chunks and virtual-function-elimination support.
- Important symbols: `GlobalDCEPass(bool InLTOPostLink)`, `AliveGlobals`, `GVDependencies`, `ConstantDependenciesCache`, `ComdatMembers`, `TypeIdMap`, `VFESafeVTables`, helpers like `MarkLive`, `AddVirtualFunctionDependencies`, `ScanVTables`.
- Dependencies/integration: module pass with classic IPO liveness plus metadata/comdat/type-metadata awareness; also exposes legacy factory `createGlobalDCEPass()`.
- Risks/study notes: header makes clear this is more than “remove unused declarations”; vtable/type metadata handling is subtle and LTO-mode-sensitive. Cached constant/global dependency maps imply performance pressure on recursive scans.
