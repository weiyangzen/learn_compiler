# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/SimplifyIndVar.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/SimplifyIndVar.h`
Purpose: declares utilities for simplifying induction-variable users and widening IVs, without defining a standalone pass. Important symbols: `IVVisitor`, `simplifyUsersOfIV`, `simplifyLoopIVs`, `WideIVInfo`, and `createWideIV`. Dependencies include `ScalarEvolution`, `DominatorTree`, `LoopInfo`, `TargetTransformInfo`, `SCEVExpander`, `PHINode`, and weak value handles for dead-inst tracking. Risk/study note: APIs return both change status and “new unswitch opportunities,” showing this utility is used as part of larger loop-optimization orchestration.
