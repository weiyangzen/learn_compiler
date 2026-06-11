# Research: sources/llvm-project/llvm/lib/Analysis/LazyCallGraph.cpp

Source group: `group-006255-844e6d873805`
Grouped report: `Docs/researches/groups/group-006255-844e6d873805_research.md`

## `sources/llvm-project/llvm/lib/Analysis/LazyCallGraph.cpp`
- Purpose: Implements LLVM’s lazy, incrementally updatable module call graph with two graph layers: full reference graph (`RefSCC`) and call-only SCC graph (`SCC`).
- Important symbols/configuration: `Node::populateSlow()` discovers call and reference edges from instructions/constants/global initializers; `EdgeSequence` maintains dense edge storage plus index map; `buildRefSCCs()` and `buildSCCs()` use Tarjan-style DFS; many mutators maintain graph consistency (`switchInternalEdgeToCall`, `switchInternalEdgeToRef`, `insertIncomingRefEdge`, `removeInternalRefEdges`, `addSplitFunction`, `removeDeadFunctions`, `replaceNodeFunction`); `LibFunctions` inject synthetic ref edges for known libcalls.
- Dependencies: IR graph primitives, `TargetLibraryInfo`, `GraphWriter`/DOT output, `PassManager`, ADT containers, optional expensive verification paths under `EXPENSIVE_CHECKS`.
- Integration role: Core CGSCC/new-pass-manager infrastructure. It supports on-demand edge population, SCC/ref-SCC traversal, printing, and incremental graph surgery as transforms mutate IR.
- Risks: Highly invariant-heavy code; correctness depends on postorder sequences, SCC/ref-SCC index maps, and DFS metadata (`DFSNumber`, `LowLink`) staying synchronized. Many operations intentionally reuse stale-but-stable heap objects after “clearing” them, so callers must respect lifetime/state assumptions. Debug-only verification hides complexity that release builds will not catch.
- Study notes: Call edges and ref edges are semantically distinct: call edges form call SCCs, but all edges participate in ref-SCC connectivity. The generic `updatePostorderSequenceForEdgeInsertion()` is the key incremental algorithm for cycle-forming edge insertion.
