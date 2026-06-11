# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/WorkList.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/WorkList.cpp`
Purpose: provides multiple analyzer worklist strategies controlling exploration order of `ExplodedNode`s. Important symbols: implementations of `WorkList` factories for `DFS`, `BFS`, `BFSBlockDFSContents`, `UnexploredFirstStack`, `UnexploredFirstPriorityQueue`, and `UnexploredFirstPriorityLocationQueue`; stats `MaxQueueSize` and `MaxReachableSize` track queue/set growth. Dependencies/integration: depends on `WorkListUnit`, `BlockEntrance`, `StackFrame`, `EntryPointStats`, and LLVM containers/priority queues; these policies directly influence analyzer traversal behavior and performance. Risks/study notes: “unexplored first” variants key reachability differently (`BlockID + StackFrame` versus `CFGBlock*`), so recursion/call-context sensitivity differs; priority queues negate visit counts to prefer less-visited locations and use insertion counters for deterministic-ish ordering.
