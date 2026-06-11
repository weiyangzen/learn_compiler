# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineDomTreeUpdater.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineDomTreeUpdater.h`
- Purpose: adapts `GenericDomTreeUpdater` to MIR dominator/post-dominator maintenance and adds block-deletion support.
- Important symbols: explicit extern template declarations for `GenericDomTreeUpdater<MachineDomTreeUpdater, MachineDominatorTree, MachinePostDominatorTree>`; `MachineDomTreeUpdater` destructor calls `flush()`; public mutation API `deleteBB`; private helpers `validateDeleteBB` and `forceFlushDeletedBB`.
- Dependencies/integration: built on `GenericDomTreeUpdater`, `MachineDominatorTree`, and forward-declared `MachinePostDominatorTree`; intended for passes mutating machine CFG while wanting maintained dominance info.
- Risks: lazy deletion is delicate: comments explicitly warn against modifying instructions in blocks queued for deletion; `validateDeleteBB` requires no predecessors and a consistent terminator state while deletion is deferred.
- Study notes: the destructor-triggered `flush()` is important operationally; the header documents invariants better than implementation details.
