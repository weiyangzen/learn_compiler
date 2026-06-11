# Research: sources/llvm-project/llvm/include/llvm/CodeGen/EdgeBundles.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/EdgeBundles.h`
- Purpose: analysis that groups CFG edges into equivalence classes where all incoming edges of a block share one bundle and all outgoing edges share another.
- Important symbols: `EdgeBundles` stores `IntEqClasses EC` keyed by `2*BBNum`/`2*BBNum+1` and per-bundle block lists in `Blocks`; exposes `getBundle`, `getNumBundles`, `getBlocks`, `view`, and `invalidate`.
- Dependencies/integration: works on `MachineFunction`; provided as both legacy wrapper pass (`EdgeBundlesWrapperLegacy`) and new-PM analysis (`EdgeBundlesAnalysis`).
- Risks/study notes: bundle numbering is derived from current `MachineBasicBlock` numbering; consumers must not assume stability across CFG mutation; `invalidate` behavior matters if downstream passes preserve or mutate CFG.
