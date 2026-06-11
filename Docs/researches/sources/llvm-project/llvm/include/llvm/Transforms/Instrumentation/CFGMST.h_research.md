# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/CFGMST.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/CFGMST.h`
Purpose: header-only template implementing CFG minimum spanning tree construction for instrumentation placement with union-find. Key symbols: `CFGMST<Edge, BBInfo>`, `AllEdges`, `BBInfos`, `buildEdges`, `computeMinimumSpanningTree`, `handleCoroSuspendEdge`; weights come from `BPI`, `BFI`, and optional loop-entry forcing via `LI`. Dependencies: CFG/loop/frequency/probability analyses plus `BasicBlockUtils`. Integration: reusable utility for profile/instrumentation passes to prefer hot/non-critical edges in MST and thus instrument fewer or safer edges. Risks/study notes: behavior depends on fake entry/exit edges, critical-edge multiplier, coroutine special-casing, and heuristics that bias entry over exit instrumentation; `Edge`/`BBInfo` must supply fields/methods assumed by the template.
