# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineDominanceFrontier.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineDominanceFrontier.h`
- Purpose: declares machine-level dominance frontier analysis in legacy and new-PM forms.
- Important symbols: `MachineDominanceFrontier` deriving from `DominanceFrontierBase<MachineBasicBlock, false>`; its `invalidate`; legacy `MachineDominanceFrontierWrapperPass`; new-PM `MachineDominanceFrontierAnalysis`.
- Dependencies/integration: depends on generic dominance-frontier infra, `MachineBasicBlock`, `MachineDominatorTree`, `MachineFunctionPass`, and `MachinePassManager`.
- Risks: dominance frontiers are CFG-sensitive, so invalidation behavior matters; no preservation contract is shown here besides the explicit `invalidate`.
- Study notes: the typedef block (`DomTreeT`, `DomTreeNodeT`, `DomSetType`, iterators) is mainly convenience; the real value is exposing MIR to generic frontier algorithms.
