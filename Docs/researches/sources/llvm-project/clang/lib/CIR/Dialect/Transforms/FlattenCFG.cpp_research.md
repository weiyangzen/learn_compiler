# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/FlattenCFG.cpp

Source group: `group-004868-6ae7eaa3046e`
Grouped report: `Docs/researches/groups/group-004868-6ae7eaa3046e_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/FlattenCFG.cpp`
- Purpose: major structural lowering pass that inlines region-based CIR control-flow constructs into flat CFG form inside the parent function region.
- Important symbols/utilities: `hasNestedOpsToFlatten` gates inside-out flattening; `rewriteRegionExitToContinue` normalizes region exits; `lowerTerminator` rewrites abstract terminators to `cir.br`; `collectThrowingCalls`, `collectResumeOps`, `buildUnwindBlock`, and `buildTerminateUnwindBlock` support EH-aware flattening.
- Covered patterns: `CIRIfFlattening`, `CIRScopeOpFlattening`, `CIRSwitchOpFlattening`, `CIRLoopOpInterfaceFlattening`, `CIRTernaryOpFlattening`, `CIRCleanupScopeOpFlattening`, and `CIRTryOpFlattening`. The pass collects these ops in post-order, then applies greedy rewrites.
- EH integration role: flattening here is what converts nested `try`/cleanup structure into explicit blocks, `try_call`, `cir.eh.initiate`, `cir.eh.dispatch`, `cir.resume`, and dispatch/cleanup routing. Later `EHABILowering` depends on this flat form.
- Cleanup-scope logic is the most complex part: it identifies exits (`yield`, `break`, `continue`, `return`, `goto`), optionally creates a shared cleanup destination slot alloca, clones cleanup blocks for EH-only paths, rewrites throwing calls to `try_call`, and chains nested cleanup resumes through outer EH handlers.
- Switch/loop specifics: switch lowering handles `equal`, `anyof`, `range`, `default`, fallthrough, and `break`; loops rewrite `ConditionOp`, `continue`, `break`, and optional step/body yields into explicit branches.
- Risks: many patterns mutate IR before all validation is finished, so some local failures intentionally still return `success()` to honor MLIR rewrite rules; there are several NYI/error paths for unexpected terminators and cleanup-region shapes; correctness depends on nested ops being flattened first, which is enforced by match failure rather than a dedicated scheduler.
- Study notes: this file is the control-flow normalization hub. Read it before EH ABI lowering, because it defines the flat CFG/EH shape that downstream passes consume.
