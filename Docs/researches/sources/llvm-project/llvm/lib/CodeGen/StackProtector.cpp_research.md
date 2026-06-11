# Research: sources/llvm-project/llvm/lib/CodeGen/StackProtector.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/StackProtector.cpp`
Purpose: determines when a function needs stack protection, records stack-layout classifications, and inserts prologue/epilogue IR for stack canary checks or defers parts to SelectionDAG.

Important symbols/configuration:
- Hidden flags: `-enable-selectiondag-sp`, `-disable-check-noreturn-call`.
- Analysis side: `SSPLayoutAnalysis::requiresStackProtector()` populates `SSPLayoutMap` with `MachineFrameInfo::SSPLK_*` categories.
- Detection helpers: `ContainsProtectableArray()`, `HasAddressTaken()`, `findStackProtectorIntrinsic()`.
- Insertion helpers: `getStackGuard()`, `CreatePrologue()`, `InsertStackProtectors()`, `CreateFailBB()`.
- Both new PM (`StackProtectorPass`) and legacy (`StackProtector`) implementations exist.

Dependencies:
- IR analyses/utilities: dominator tree, branch probabilities, `OptimizationRemarkEmitter`, EH personality helpers, libcall lowering.
- Target hooks: `TargetLowering::getIRStackGuard`, `getSSPStackGuardCheck`, `useStackGuardXorFP`, `insertSSPDeclarations`.

Integration role:
- Runs late enough to use target/libcall lowering details, but still at IR level.
- Writes layout metadata later copied into `MachineFrameInfo` via `SSPLayoutInfo::copyToMachineFrameInfo()`.

Risks:
- Funclet-based EH personalities are explicitly skipped.
- Strong-mode address-taken analysis is conservative and recursive through GEP/PHI/casts; false positives intentionally trigger protection.
- SelectionDAG/IR split is subtle: `HasPrologue` and `HasIRCheck` coordinate with later codegen to avoid double instrumentation.
- Noreturn call instrumentation depends on `DisableCheckNoReturn` and throwability.

Study notes:
- This file mixes policy, analysis, and IR rewriting; read `requiresStackProtector()` first, then `InsertStackProtectors()`.
- `HasAddressTaken()` is a key conservative escape analysis tailored to SSP heuristics, not a general alias analysis.
