# Research: sources/llvm-project/clang/lib/CodeGen/CodeGenPGO.cpp

Source group: `group-004889-868484fc6cf3`
Grouped report: `Docs/researches/groups/group-004889-868484fc6cf3_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CodeGenPGO.cpp`
- Purpose: implements instrumentation-based PGO and source coverage plumbing for functions, including region-counter assignment, profile hash generation, count propagation, branch weights, value profiling, and MC/DC support.
- Important symbols/configuration: `EnableValueProfiling` is a hidden CLI toggle; `PGOHash` defines stable AST-shape hashing with versioned compatibility (`PGO_HASH_V1`..`V4`); `MapRegionCounters` assigns `CounterPair`s and tracks MC/DC decisions/leaves; `ComputeRegionCounts` propagates loaded counts through control flow to statement-level counts. Coverage behavior depends on `hasProfileClangInstr()`, `CoverageMapping`, `MCDCCoverage`, `MCDCMaxConds`, indexed profile version, and `llvm::EnableSingleByteCoverage`.
- Dependencies: uses `CodeGenPGO.h`, `CodeGenFunction`, coverage mapping generation, Clang AST visitors, frontend diagnostics, LLVM profiling intrinsics/MDBuilder/MD5, and `llvm::IndexedInstrProfReader`.
- Integration role: `assignRegionCounters()` is the entry point from function emission. It filters unsupported/irrelevant declarations, names the function for PGO, builds counter maps, optionally emits coverage mapping, loads profile records, computes derived statement counts, and annotates emitted IR with counts or profiling intrinsics.
- Risks: hash-version compatibility is delicate; changing AST traversal or `HashType` ordering invalidates profiles. `ComputeRegionCounts` contains nontrivial control-flow arithmetic for loops/switches/short-circuit operators, so regressions can silently corrupt weights. MC/DC bookkeeping has hard-coded condition limits and exclusion paths that can desynchronize bitmap allocation vs. updates if changed carelessly.
- Study notes: focus on `mapRegionCounters()`, `emitCounterSetOrIncrement()`, `loadRegionCounts()`, and the `CodeGenFunction::createProfileWeights*` helpers. The profile-version branches are especially important for backward compatibility and single-byte coverage mode.
