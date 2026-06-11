# Research: sources/llvm-project/llvm/include/llvm/ADT/GenericCycleInfo.h

Source group: `group-006152-bd503d49b334`
Grouped report: `Docs/researches/groups/group-006152-bd503d49b334_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/GenericCycleInfo.h`
- Purpose: public template API for representing cycles in any SSA-like CFG, abstracted over LLVM IR or Machine IR via `ContextT`.
- Important symbols: `GenericCycle` stores `ParentCycle`, `TopLevelCycle`, `Entries`, `Children`, `Blocks`, `Depth`, and `ExitBlocksCache`; `GenericCycleInfo` stores `Context`, `BlockNumberEpoch`, `BlockMap`, and `TopLevelCycles`.
- Dependencies: includes `GenericSSAContext.h`, `GraphTraits.h`, `SetVector`, debug/raw_ostream support; cycle tree traversal is exposed via custom child/top-level iterators and `GraphTraits<GenericCycle*>`.
- Integration role: this is the stable interface consumed by analyses/transforms that need cycle queries such as containment, entries, exits, depth, smallest common cycle, or printing/verification.
- Risks: `getHeader()` assumes at least one entry; mutating helpers are friend-only and must clear caches; comments note depth values are monotonic but not necessarily contiguous; top-level cycles use `nullptr` as an implicit parent convention.
- Study notes: the design separates representation from computation cleanly; `contains(const BlockT*)` is block-set membership, while `contains(const GenericCycle*)` is ancestry-aware and implemented in the `.Impl` file.
