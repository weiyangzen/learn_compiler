# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachinePostDominators.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachinePostDominators.h`
- Purpose: exposes post-dominator tree analysis for machine CFGs.
- Important symbols: explicit instantiations for `DominatorTreeBase<MachineBasicBlock, true>` and `DomTreeBuilder` operations; `MachinePostDominatorTree` adds `invalidate` and array-based `findNearestCommonDominator`; new-PM analysis/printer and legacy wrapper pass are provided.
- Dependencies: `MachineDominators.h`, compiler ABI macros.
- Integration role: used by machine region analysis and any transform needing post-dominance in MIR.
- Risks: `findNearestCommonDominator(ArrayRef<...>)` can return `nullptr` when the common node is the virtual root, so callers must handle non-real dominance roots.
- Study notes: pair with `MachineRegionInfo.h`, which requires both dominators and post-dominators.
