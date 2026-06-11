# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegAllocPriorityAdvisor.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegAllocPriorityAdvisor.h`
Declares priority-advisor interfaces for greedy allocation queue ordering. Core symbols are `RegAllocPriorityAdvisor`, `DefaultPriorityAdvisor`, `DummyPriorityAdvisor`, provider classes, and legacy/new analyses; dependencies include `SlotIndexes`, `LiveIntervals`, `VirtRegMap`, `RegisterClassInfo`, and `RAGreedy`. Integration role: separate policy surface from eviction advice, with optional ML-backed providers and reward logging. Risks/study notes: invalidation in the new analysis explicitly depends on `SlotIndexesAnalysis`, and `Dummy` mode exists only for debugging semantics, not optimization quality.
