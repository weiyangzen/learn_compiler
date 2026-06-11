# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/PointerFlow/PointerFlowFormat.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Analyses/PointerFlow/PointerFlowFormat.h`
- Purpose: JSON helpers for serializing pointer-flow edge maps.
- Important symbols: `edgeSetToJSON`, `edgeSetFromJSON`.
- Dependencies/integration/risk: encodes each source node with its destination list as nested arrays; decoding must preserve grouping and relies on shared `EntityPointerLevel` JSON codecs.
