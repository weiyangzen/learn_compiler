# Research: sources/llvm-project/llvm/include/llvm/Analysis/GenericDomTreeUpdater.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/GenericDomTreeUpdater.h`
- Purpose: generic eager/lazy updater for dominator-style trees, abstracting over forward and post-dominators and reused by IR and machine code.
- Important symbols: `UpdateStrategy`, `applyUpdates`, `applyUpdatesPermissive`, `splitCriticalEdge`, `getDomTree`, `getPostDomTree`, `flush`, pending-update indices, deleted-BB tracking.
- Dependencies: `ArrayRef`, `SmallSet`, tree-specific `UpdateType`.
- Integration role: central mutation protocol for CFG-changing passes; lazy mode batches updates and deferred block deletions until flush points.
- Risks/study notes: comments are strict about update legality and ordering. The API assumes IR/CFG has already been mutated before submission; violating that contract invalidates the internal edge-existence checks.
