# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopVersioning.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopVersioning.h`
Purpose: declares a helper class for loop versioning via runtime alias checks, producing a fast “versioned” loop and a fallback loop. Important symbols: `LoopVersioning`, `versionLoop`, `getVersionedLoop`, `getNonVersionedLoop`, and the no-alias metadata pipeline `prepareNoAliasMetadata` / `annotateInstWithNoAlias`. Dependencies include `LoopAccessInfo`, `LoopInfo`, `DominatorTree`, `ScalarEvolution`, `ValueToValueMapTy`, `RuntimePointerCheck`, and `LoopUtils` for support routines like `findDefsUsedOutsideOfLoop`. Risk/study note: the class assumes a preheader and currently supports only single-exit loops; callers must satisfy those preconditions before using it.
