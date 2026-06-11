# Research: sources/llvm-project/llvm/include/llvm/CodeGen/DAGCombine.h

Source group: `group-006169-446f08bd21a9`
Grouped report: `Docs/researches/groups/group-006169-446f08bd21a9_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/DAGCombine.h`
- Purpose: defines `CombineLevel`, the SelectionDAG combine phase enum.
- Important symbols: `BeforeLegalizeTypes`, `AfterLegalizeTypes`, `AfterLegalizeVectorOps`, `AfterLegalizeDAG`.
- Dependencies: none.
- Integration role: shared phase identifier for DAG-combine logic and hooks.
- Risks: none in the header itself; semantic meaning depends on pipeline stage ordering elsewhere.
- Study notes: tiny but foundational vocabulary for SelectionDAG transforms.
