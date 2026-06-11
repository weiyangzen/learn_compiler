# Research: sources/llvm-project/llvm/include/llvm/Analysis/MemorySSA.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/MemorySSA.h`
- Purpose: defines LLVM’s memory-SSA IR overlay, walkers, iterators, verification, and analysis/pass wrappers.
- Important symbols: `MemoryAccess`, `MemoryUseOrDef`, `MemoryUse`, `MemoryDef`, `MemoryPhi`, `MemorySSA`, `MemorySSAWalker`, `DoNothingMemorySSAWalker`, `upward_defs_iterator`, `def_chain_iterator`, `ensureOptimizedUses`, `locallyDominates`, `verifyMemorySSA`, `MemorySSAAnalysis`, `MemorySSAWrapperPass`.
- Dependencies: built atop `AliasAnalysis`, `MemoryLocation`, `PHITransAddr`, dominators, intrusive lists, and LLVM `User`/`DerivedUser` infrastructure.
- Integration role: represents memory state flow as SSA values for loads/stores/calls, enabling clobber walks and update-friendly alias-sensitive optimization infrastructure.
- Risks/study notes: there are two distinct link structures: defining-access chains and optional optimized links; clients must understand which chain they want. `MemoryPhi` guarantees one phi per block and forbids def-side disambiguation on RHS for SSA connectivity reasons.
