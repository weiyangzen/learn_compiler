# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/WorkList.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/WorkList.h`
- Declares the analyzer exploration queue abstraction used by `CoreEngine`; `WorkListUnit` bundles `ExplodedNode*`, `BlockCounter`, optional `CFGBlock*`, and next statement index.
- `WorkList` is a strategy interface with `enqueue`/`dequeue` and factory constructors for DFS/BFS/unexplored-first variants; it also carries the current `BlockCounter`.
- Risk/integration: `enqueue(ExplodedNode*)` asserts the node is not at `PostStmtKind`, so callers must respect engine phase invariants.
