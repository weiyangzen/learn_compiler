# Research: sources/llvm-project/llvm/lib/IR/MetadataImpl.h

Source group: `group-006352-19aa634f9542`
Grouped report: `Docs/researches/groups/group-006352-19aa634f9542_research.md`

## `sources/llvm-project/llvm/lib/IR/MetadataImpl.h`
Purpose: private helpers backing metadata uniquing/storage. Important symbols: `getUniqued()` and `MDNode::storeImpl()` overloads that decide `Uniqued` vs `Distinct` vs `Temporary` insertion behavior.
Dependencies/integration: used by `Metadata.cpp` implementations and generic `DenseSet`-based uniquing stores in `LLVMContextImpl`. Risks/study notes: tiny file, but it encodes the policy boundary for when nodes enter context-global stores versus staying temporary.
