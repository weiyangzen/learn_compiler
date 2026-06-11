# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalMergeFunctions.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalMergeFunctions.h`
- Purpose: declares a module-level function-merging facility driven by stable function hashes and cross-module metadata, aimed at binary-size reduction.
- Important symbols: `HashFunctionMode` (`Local`, `BuildingHashFuncion`, `UsingHashFunction`), `ParamLocs`/`ParamLocsVecTy`, core worker class `GlobalMergeFunc`, and new-PM wrapper `GlobalMergeFuncPass`. `MergingInstanceSuffix` is the naming convention for merged instances.
- Dependencies: depends on `llvm/CGData/StableFunctionMap.h`, `ModuleSummaryIndex`, `Module`, and pass-manager APIs.
- Integration role: designed as a two-round mechanism: analyze/build stable-function map, then emit or consume that map to create parameterized merged functions, relying on linker ICF for final deduplication.
- Risks/invariants: correctness depends on stable hashing plus accurate parameter-difference tracking. The merge mode is contextual (`initializeMergerMode`), and cross-module behavior implies sensitivity to summary/index availability and naming conventions.
- Study notes: important entry points are `analyze`, `emitFunctionMap`, and `merge`; the header comment is the clearest statement of the intended pipeline.
