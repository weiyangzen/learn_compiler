# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetTransformInfo.cpp

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetTransformInfo.cpp`
Purpose: Hexagon-specific TTI implementation guiding scalar/loop/vector optimizations, especially HVX auto-vectorization, masked memory legality, vector costs, peeling/unrolling, and lookup-table emission. Important configuration is `hexagon-autohvx`, `hexagon-allow-scatter-gather-hvx`, `force-hvx-float`, `hexagon-emit-lookup-tables`, and `hexagon-masked-vmem`; `FloatFactor` inflates floating-point vectorization cost.

Dependencies/integration: uses `HexagonSubtarget`, generic TTI hooks, loop peeling/unrolling utilities, and pre-isel HVX type checks via `ST.isTypeForHVX`. Risks/study notes: HVX vectorization is opt-in via `hexagon-autohvx`, non-HVX FP vectors are often treated as prohibitively expensive, masked gather/scatter legality is tightly shape/alignment constrained, and several costs are heuristic constants rather than true cycle models.
