# Research: sources/llvm-project/llvm/include/llvm/Analysis/ScopedNoAliasAA.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ScopedNoAliasAA.h`
Purpose: declares metadata-driven alias analysis for scoped `noalias`/alias-scope metadata. Important symbols: `ScopedNoAliasAAResult` with `alias`, `getModRefInfo`, `collectScopedDomains`, `mayAliasInScopes`; new-PM analysis `ScopedNoAliasAA`; legacy wrapper `ScopedNoAliasAAWrapperPass`; factory `createScopedNoAliasAAWrapperPass`. Dependencies tie into `AliasAnalysis.h`, pass managers, `MDNode`, `MemoryLocation`, `FenceInst`, and `CallBase`, so this plugs into the standard AA result chain. Risks/study notes: the result is declared stateless and never invalidated, so all behavior must derive purely from current IR metadata; misuse or malformed metadata can directly affect alias answers.
