# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegAllocEvictionAdvisor.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegAllocEvictionAdvisor.h`
Defines the greedy RA eviction-advisor abstraction. Key pieces are `LiveRangeStage`, `EvictionCost`, `RegAllocEvictionAdvisor`, provider/analysis wrappers for legacy and new PM, and `DefaultEvictionAdvisor`; dependencies include `LiveInterval`, `LiveRegMatrix`, `VirtRegMap`, `RegisterClassInfo`, and ML-oriented provider factories. Integration role: pluggable policy surface for deciding evictions and logging training rewards. Risks/study notes: many heuristics are only declared here (`getOrderLimit`, `canAllocatePhysReg`, urgent eviction), advisor lifetime differs between PMs, and `Default/Release/Development` modes imply behavior outside this header.
