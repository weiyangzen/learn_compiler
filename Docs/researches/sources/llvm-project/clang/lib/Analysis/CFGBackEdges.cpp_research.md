# Research: sources/llvm-project/clang/lib/Analysis/CFGBackEdges.cpp

Source group: `group-004844-446e6188af78`
Grouped report: `Docs/researches/groups/group-004844-446e6188af78_research.md`

## `sources/llvm-project/clang/lib/Analysis/CFGBackEdges.cpp`
- Purpose: identifies CFG back edges and tags loop-like backedge sources that are not represented by structured loop metadata.
- Important symbols: `VisitClockTimes` stores DFS pre/post timestamps; `findCFGBackEdges()` performs iterative DFS from `CFG::getEntry()` and records edges to currently active ancestors; `findNonStructuredLoopBackedgeNodes()` filters backedge sources whose `getLoopTarget()` is null; `isBackedgeCFGNode()` treats either structured loop nodes or discovered non-structured backedge nodes as loop-backedge nodes.
- Dependencies: depends only on `CFG` APIs (`getEntry()`, block IDs, successor iterators, `getLoopTarget()`, terminators) plus LLVM `DenseMap`/`SmallDenseSet`.
- Integration role: augments CFG-based analyses with loop/backedge knowledge for irreducible or goto-driven cycles that `CFGBuilder` cannot encode purely via structured loop targets.
- Risks/limitations: traversal starts at entry and ignores unreachable subgraphs; non-structured detection is intentionally gated on presence of direct/indirect gotos, so unusual cycles without goto-based evidence are not specially classified here.
- Study notes: the implementation is textbook DFS with explicit stack; the key detail is that a backedge is detected when successor `Pre` exists but `Post` does not.
