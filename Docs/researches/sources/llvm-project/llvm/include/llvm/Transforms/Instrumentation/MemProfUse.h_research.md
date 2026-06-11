# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/MemProfUse.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/MemProfUse.h`
Purpose: declares profile-use-side MemProf pass plus utility routines for IR/profile correlation. Key symbols: `MemProfUsePass`, `annotateGlobalVariables`, `MemoryProfileFileName`, `FS`; namespace `memprof` functions `extractCallsFromIR`, `computeUndriftMap`, `LocToLocMap`. Dependencies: profiling data types (`DataAccessProf`, `MemProf`), VFS, `IndexedInstrProfReader`, `TargetLibraryInfo`. Integration: this is the bridge from offline memory profile data back into IR annotations, including call extraction and source-location drift correction. Risks/study notes: profile matching is location/GUID-sensitive; undrifting logic indicates fragility under source/IR movement.
