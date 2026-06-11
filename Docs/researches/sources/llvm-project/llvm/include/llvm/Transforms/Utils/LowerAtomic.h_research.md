# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerAtomic.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerAtomic.h`
Purpose: exposes helpers that lower atomic IR operations into plain load/store/compare sequences for environments where that is legal. Important API: `lowerAtomicCmpXchgInst`, `buildCmpXchgValue`, `lowerAtomicRMWInst`, and `buildAtomicRMWValue`. Dependencies are intentionally narrow: atomic instruction classes and `IRBuilderBase`. Risk/study note: legality is externalized to the caller or pass policy; this header only promises primitive lowering, not memory-model correctness in arbitrary environments.
