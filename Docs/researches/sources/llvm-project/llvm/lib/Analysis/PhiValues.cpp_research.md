# Research: sources/llvm-project/llvm/lib/Analysis/PhiValues.cpp

Source group: `group-006259-c119277c971c`
Grouped report: `Docs/researches/groups/group-006259-c119277c971c_research.md`

## `sources/llvm-project/llvm/lib/Analysis/PhiValues.cpp`
- Purpose: computes non-PHI values reachable from each PHI through PHI-only edges, with cache invalidation on IR mutation.
- Important symbols/config: `PhiValuesCallbackVH` invalidation hooks, `processPhi`, `getValuesForPhi`, `invalidateValue`, `releaseMemory`, `print`; analysis and printer/wrapper passes.
- Dependencies: `PhiValues.h`, `SmallVector`, `Instructions.h`, pass initialization.
- Integration role: uses Tarjan SCC discovery with Nuutila-style improvements over the PHI graph. Caches SCC-wide reachable sets (`ReachableMap`) and filtered non-PHI sets (`NonPhiReachableMap`) keyed by depth/component number.
- Risks/study notes: invalidation scans all cached reachable sets to find components touching a value, which is simple but potentially expensive. The callback value handles guard against stale caches after deletion or RAUW, but only for tracked values already seen during traversal.
