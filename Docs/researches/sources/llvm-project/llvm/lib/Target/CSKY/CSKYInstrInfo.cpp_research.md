# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo.cpp

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo.cpp`
- Purpose: implements `TargetInstrInfo` behavior for branches, copies, constant materialization, stack-slot accesses, global-base setup, and instruction sizing.
- Important symbols: `analyzeBranch` / `insertBranch` / `removeBranch` / `reverseBranchCondition` provide branch-structure reasoning, `movImm` expands 32-bit constants differently for E2 vs non-E2, `storeRegToStackSlot` / `loadRegFromStackSlot` choose GPR/FPR/carry spill ops, `copyPhysReg` handles cross-class moves including carry-flag transfers, and `getGlobalBaseReg` materializes `_GLOBAL_OFFSET_TABLE_` through a constant-pool load into `R28`.
- Integration, risks, study notes: this file is consumed by frame lowering, constant-island sizing, and generic branch-folding infrastructure; high-value details are `getInstSizeInBytes` special cases for `CONSTPOOL_ENTRY`, `PseudoTLSLA32`, inline asm, and carry spill pseudos, plus non-E2 copy/carry paths that depend on restricted low-register availability.
