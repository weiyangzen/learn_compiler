# Research: sources/llvm-project/llvm/lib/Analysis/DomTreeUpdater.cpp

Source group: `group-006252-77ffdf067254`
Grouped report: `Docs/researches/groups/group-006252-77ffdf067254_research.md`

## `sources/llvm-project/llvm/lib/Analysis/DomTreeUpdater.cpp`
- Purpose: explicit instantiation and `DomTreeUpdater` logic for incrementally maintaining dominator/postdominator trees while CFG blocks are deleted.
- Key symbols:
  - Template instantiations for `GenericDomTreeUpdater<DomTreeUpdater, DominatorTree, PostDominatorTree>`.
  - `deleteBB`, `callbackDeleteBB`, `forceFlushDeletedBB`, `validateDeleteBB`, `dump`.
- Dependencies/integration:
  - Built on `GenericDomTreeUpdaterImpl`, `PostDominators`, IR block/instruction manipulation.
  - Supports eager vs lazy update strategies.
- Important behavior:
  - Lazy deletion defers physical block removal until flush; eager deletion removes immediately.
  - `validateDeleteBB` requires no predecessors, RAUWs all live uses with poison, erases instructions, and inserts `unreachable` to keep IR valid.
  - Callback deletion supports custom deletion ownership after unlinking from parent.
- Risks/study notes:
  - Deferred blocks must remain untouched except for the synthetic `unreachable`; assertions enforce this.
  - Replacing all remaining uses with poison is intentionally destructive and assumes block is unreachable/dead.
