# Research: sources/llvm-project/llvm/lib/CodeGen/BasicBlockSectionsProfileReader.cpp

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/BasicBlockSectionsProfileReader.cpp`
- Purpose: implements the reader/pass for `-basic-block-sections` profiles, loading per-function BB clustering, cloning paths, CFG edge counts/hashes, and prefetch metadata from a text file into `ProgramOptimizationProfile`.
- Important symbols/configuration: `parseUniqueBBID` parses `bbid[.cloneid]`; `ReadProfile` dispatches by optional `vN` header to `ReadV0Profile` or `ReadV1Profile`; `doInitialization(Module&)` builds `FunctionNameToDIFilename` from `DISubprogram`/`DICompileUnit` before parsing. V1 supports specifiers `m/f/c/p/g/h/t/i`; V0 uses `!func` and `!!bb...`.
- Dependencies/integration: depends on `MemoryBuffer`, `LineIterator`, `UniqueBBID`, debug-info filenames, and LLVM pass plumbing (`BasicBlockSectionsProfileReaderWrapperPass`, analysis key). Query helpers (`getClusterInfoForFunction`, `getClonePathsForFunction`, `getEdgeCount`, prefetch accessors) are the integration surface for later CodeGen passes.
- Risks/study notes: parsing is strict and aborts via `report_fatal_error` on malformed or duplicate entries; aliasing is normalized via `FuncAliasMap`/`getAliasName`, so name-to-profile resolution matters; matching internal-linkage functions relies only on debug-info filename equality, which is intentionally narrow.
