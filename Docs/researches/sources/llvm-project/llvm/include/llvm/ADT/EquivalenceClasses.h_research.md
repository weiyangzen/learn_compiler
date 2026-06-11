# Research: sources/llvm-project/llvm/include/llvm/ADT/EquivalenceClasses.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/EquivalenceClasses.h`
Purpose: union-find / Tarjan-style equivalence classes with deterministic outer iteration and class-member iteration. Core pieces are `ECValue` with stolen-bit leader encoding, `TheMapping` (`DenseMap<ElemTy, ECValue*>`), `Members`, `insert`, `unionSets`, `findLeader`, `erase`, `eraseClass`, `isEquivalent`, and `member_iterator`; it depends on `DenseMap`, `SmallVector`, `iterator_range`, and `BumpPtrAllocator`. Risks/study notes: node storage is bump-allocated and not individually freed, `erase` rewires intrusive class lists with several subtle leader/end-of-list cases, copying only reconstructs from observable class structure, and correctness relies on pointer-bit tagging in `Next`.
