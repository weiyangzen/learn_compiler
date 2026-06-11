# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/FunctionImportUtils.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/FunctionImportUtils.h`
- Purpose: handles global/linkage/name processing required by ThinLTO function importing/exporting.
- Important symbols/config: `FunctionImportGlobalProcessing` with module/index/import set, `ClearDSOLocalOnDeclarations`, used-set/COMDAT rename tracking, and `run`; convenience entry point `renameModuleForThinLTO`.
- Dependencies/integration: tied to `ModuleSummaryIndex`, `GlobalValue` linkage/renaming, COMDATs, GUID sets, and ThinLTO import/export policy.
- Risks/study notes: ELF `dso_local` clearing is target-mode sensitive and intentionally conservative for PIC; locals may need promotion/renaming, but some are non-renamable (`llvm.used`-related validation in debug builds).
