# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/PromoteMemToReg.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/PromoteMemToReg.h`
Purpose: exposes the core SSA-promotion API for allocas. Important symbols: `isAllocaPromotable` and `PromoteMemToReg(ArrayRef<AllocaInst*>, DominatorTree&, AssumptionCache*)`. Dependencies are intentionally focused on allocas, dominance, and assumptions; CFG is promised unchanged. Risk/study note: promotability is stricter than “loads and stores only” because lifetime-marker usage through GEP/bitcast layers is also constrained.
