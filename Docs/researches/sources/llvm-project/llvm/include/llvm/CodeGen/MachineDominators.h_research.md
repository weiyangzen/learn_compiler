# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineDominators.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineDominators.h`
- Purpose: defines MIR dominator tree data structures, builders, printer/analysis passes, and graph traits.
- Important symbols: `MachineDominatorTree` extending `DomTreeBase<MachineBasicBlock>` with MIR-specific `dominates(const MachineInstr*, const MachineInstr*)`; `DomTreeBuilder` template instantiations for calculate/update/verify; `MachineDominatorTreeAnalysis`; `MachineDominatorTreeWrapperPass`; `GraphTraits` specializations for tree traversal.
- Dependencies/integration: central CFG analysis dependency for many MIR transforms; uses `MachineBasicBlock`, `MachineInstr`, `MachinePassManager`, generic dom-tree support, and `std::optional` to lazily hold wrapper-pass state.
- Risks: same-block instruction dominance is implemented by linear scan from block begin to first match, so callers must only compare instructions in the same current block list state; wrapper pass notes verifier interaction when passes do not run.
- Study notes: this header is the main MIR dominance entry point; distinguish block dominance from instruction dominance, and note the coexistence of builder APIs, analysis passes, and graph-traits plumbing.
