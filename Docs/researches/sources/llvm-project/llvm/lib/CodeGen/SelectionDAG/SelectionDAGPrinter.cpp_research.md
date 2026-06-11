# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGPrinter.cpp

Source group: `group-006311-050de08dfb0e`
Grouped report: `Docs/researches/groups/group-006311-050de08dfb0e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAGPrinter.cpp`
- Purpose: debug-only graph visualization for `SelectionDAG` and `ScheduleDAGSDNodes` using DOT/GraphWriter.
- Important symbols/config:
  - `DOTGraphTraits<SelectionDAG*>` defines node labels, edge labels, edge styling, graph name, root edge, and optional node attributes.
  - user-facing helpers: `SelectionDAG::viewGraph`, `dumpDotGraph`, `clearGraphAttrs`, `setGraphAttrs`, `setGraphColor`, `setSubgraphColor`.
  - scheduler-side hooks: `ScheduleDAGSDNodes::getGraphNodeLabel`, `getCustomGraphFeatures`.
- Dependencies and integration:
  - Uses `GraphWriter`, `DefaultDOTGraphTraits`, `SDNodeIterator`, and debug infrastructure.
  - Integrates with `SelectionDAGISel.cpp` via `view-*dags` flags; visualization points there call `SelectionDAG::viewGraph()`.
- Key behavior:
  - Colors glue edges red/bold and chain edges blue/dashed.
  - In debug builds, node IDs use `PersistentId`; otherwise pointer identity is used.
  - Supports per-node attribute overlays when ABI-breaking checks are enabled.
  - `setSubgraphColor` recursively colors predecessor subgraphs but hard-limits traversal depth to 20.
- Risks:
  - Debug-only behavior means issues may only reproduce in assert/debug builds.
  - Graph attribute APIs silently degrade to error messages outside the required build configuration.
  - Recursive subgraph coloring truncates deep DAGs, which can hide relevant context during debugging.
- Study notes:
  - Useful for understanding chain/glue topology and scheduler grouping.
  - When reading dumps, remember edges target result numbers, not just nodes, so multi-result nodes matter.
