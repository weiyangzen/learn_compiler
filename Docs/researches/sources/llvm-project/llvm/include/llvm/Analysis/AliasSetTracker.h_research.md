# Research: sources/llvm-project/llvm/include/llvm/Analysis/AliasSetTracker.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/AliasSetTracker.h`
Purpose: groups memory locations and unknown-memory instructions into disjoint alias sets over immutable IR. Important symbols are intrusive-list node `AliasSet` with forwarding, `MemoryLocs`, `UnknownInsts`, access/alias lattices, and `AliasSetTracker` with `PointerMap`, `AliasSets`, `AliasAnyAS`, and merge/saturation helpers like `collapseForwardingIn` and `mergeAllAliasSets`. Dependencies are `MemoryLocation`, `BatchAAResults`, `ilist`, and `ValueHandle` machinery. Risks/study notes: precision can collapse sharply once the tracker saturates into `AliasAny`, forwarding/reference-count maintenance is subtle, and the header explicitly warns the tracker is only valid on immutable IR.
