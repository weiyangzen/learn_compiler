# Research: sources/llvm-project/llvm/lib/Analysis/MemorySSA.cpp

Source group: `group-006258-7b5e93ced722`
Grouped report: `Docs/researches/groups/group-006258-7b5e93ced722_research.md`

## `sources/llvm-project/llvm/lib/Analysis/MemorySSA.cpp`
- Implements the core `MemorySSA` data structure: construction, renaming, clobber walking, optimization of `MemoryUse` links, verification, printing, and both new/legacy pass entrypoints.
- Key configuration is local and global: `DotCFGMSSA`, `MaxCheckLimit`, `VerifyMemorySSA`, plus `LiveOnEntryDef` as the synthetic root memory definition. `MemoryLocOrCall` is the important query key that unifies `MemoryLocation` and call-based mod/ref queries.
- Main query path is `MemorySSA::ClobberWalkerBase::getClobberingMemoryAccessBase()` into `ClobberWalker::findClobber()`, with `instructionClobbersQuery()` and `areLoadsReorderable()` encoding the aliasing/ordering semantics. `getInvariantGroupClobberingInstruction()` is an extra fast path for `!invariant.group`.
- Build path is `buildMemorySSA()` → `placePHINodes()` → `renamePass()`; maintenance helpers include access/def lists, local domination numbering, `createNewAccess()`, and unreachable-block handling via `markUnreachableAsLiveOnEntry()`.
- Dependencies are deep on `AliasAnalysis`, `BatchAAResults`, `DominatorTree`, IDF placement, loop support, LLVM IR instruction classes, graph/CFG printers, and both pass managers.
- Risks/study notes: behavior is intentionally capped by `MaxCheckLimit`; several intrinsics are special-cased out of clobbering; ordering and aliasing are partially conflated for atomics/volatiles; verification explicitly documents BasicAA instability; the best reading order is `createNewAccess()`, `buildMemorySSA()`, `findClobber()`, then `ensureOptimizedUses()`.
