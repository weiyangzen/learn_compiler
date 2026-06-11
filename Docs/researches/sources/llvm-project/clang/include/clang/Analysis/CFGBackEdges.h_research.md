# Research: sources/llvm-project/clang/include/clang/Analysis/CFGBackEdges.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/CFGBackEdges.h`
- Purpose: declares utilities for finding back edges in Clang CFGs, including unstructured loops caused by `goto`.
- Important symbols: `findCFGBackEdges`, `findNonStructuredLoopBackedgeNodes`, and `isBackedgeCFGNode`.
- Dependencies/integration: operates directly on `CFG`/`CFGBlock`; complements built-in structured-loop metadata like `CFGBlock::getLoopTarget()`.
- Risks/study notes: API explicitly covers irreducible/unstructured CFGs, not just structured language loops.
