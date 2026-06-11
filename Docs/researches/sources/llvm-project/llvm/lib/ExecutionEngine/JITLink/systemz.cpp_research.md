# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/systemz.cpp

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/systemz.cpp`
Defines SystemZ edge names, constant null/stub block templates, and a late optimization pass that bypasses PLT/GOT indirection when direct branching becomes possible. Important symbols are `NullPointerContent`, `Pointer64JumpStubContent`, `getEdgeKindName`, and `optimizeGOTAndStubAccesses`. Dependencies are `systemz.h`, graph/edge iteration, and `printEdge` debug helpers. Risks/study notes: the optimization assumes precise stub/GOT block shapes and sizes, then rewrites `DeltaPLT32dbl` to `Delta32dbl` only if displacement fits 33-bit signed range.
