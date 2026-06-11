# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600OptimizeVectorRegisters.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600OptimizeVectorRegisters.cpp`
Purpose: machine pass that merges compatible `REG_SEQUENCE` vectors so swizzlable consumers can reuse an existing vector plus channel remapping instead of materializing another full vector. Important symbols: `RegSeqInfo`, `R600VectorRegMerger`, swizzle eligibility via `canSwizzle`, merge strategies `tryMergeUsingCommonSlot` / `tryMergeUsingFreeSlot`, and rewrite path `RebuildVector` + `SwizzleInput`; it depends on `R600InstrInfo`, `MachineRegisterInfo`, SSA form, and swizzlable consumers such as TEX/export-swizzle instructions. Integration/risk: scheduled pre-regalloc in `R600PassConfig`; the pass preserves CFG but currently always returns `false` even when rewriting instructions, and it only reasons within a basic block, so analysis invalidation/reporting may be suspect.
