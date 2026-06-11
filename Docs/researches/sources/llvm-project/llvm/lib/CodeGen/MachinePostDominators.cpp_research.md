# Research: sources/llvm-project/llvm/lib/CodeGen/MachinePostDominators.cpp

Source group: `group-006293-7b64b423f171`
Grouped report: `Docs/researches/groups/group-006293-7b64b423f171_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachinePostDominators.cpp`
Purpose: provides machine-function post-dominator tree analysis and wrapper pass plumbing.

Important symbols/configuration:
- Explicit template instantiations for `DominatorTreeBase<MachineBasicBlock, true>` and `DomTreeBuilder::{Calculate,InsertEdge,DeleteEdge,ApplyUpdates,Verify}` define the machine postdom implementation boundary.
- `MachinePostDominatorTreeAnalysis::run` is the new pass manager entry.
- `MachinePostDominatorTreeWrapperPass` is the legacy pass-manager wrapper; `runOnMachineFunction` just recalculates and preserves all.
- `MachinePostDominatorTree::findNearestCommonDominator` handles multiple blocks and returns `nullptr` when the virtual root is reached.

Dependencies:
- Uses generic dominator-tree construction from `GenericDomTreeConstruction.h`.
- Depends on global verification toggle `VerifyMachineDomInfo`.

Integration role:
- Supplies postdom information to other machine analyses/passes, including region formation in `MachineRegionInfo.cpp`.
- Supports both new PM analysis queries and old PM wrapper usage.

Risks:
- Minimal local logic; correctness mostly depends on generic domtree code and CFG validity.
- `findNearestCommonDominator` returning `nullptr` at the virtual root is important for callers to handle explicitly.

Study notes:
- This file is mostly pass/analysis wiring rather than algorithmic code.
- The key distinction from machine dominators is the `true` template parameter for postdom mode and the virtual-root behavior.
