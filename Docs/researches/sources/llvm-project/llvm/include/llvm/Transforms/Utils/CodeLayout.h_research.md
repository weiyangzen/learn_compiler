# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/CodeLayout.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CodeLayout.h`
- Purpose: declares profile-guided layout algorithms for block/function ordering.
- Important symbols/config: CFG node-edge data types `EdgeT`/`EdgeCount`; ExtTSP APIs (`computeExtTspLayout`, `calcExtTspScore`); cache-directed sort with `CDSortConfig` tuning cache geometry, chain size, and locality scoring.
- Dependencies/integration: pure algorithmic utilities over arrays of sizes/counts/call offsets; independent of core IR classes.
- Risks/study notes: APIs assume nodes are indexed `[0, |V|)` and current order is identity; score/layout quality is heuristic and profile-dependent, so callers need stable mapping from IR entities to integer node IDs.
