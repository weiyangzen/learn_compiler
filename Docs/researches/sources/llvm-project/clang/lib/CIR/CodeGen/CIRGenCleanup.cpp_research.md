# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCleanup.cpp

Source group: `group-004859-1d8baf40a45e`
Grouped report: `Docs/researches/groups/group-004859-1d8baf40a45e_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCleanup.cpp`
Purpose: implementation of cleanup bookkeeping and emission. It maps scope-exit semantics onto `cir.cleanup.scope` regions and coordinates deferred cleanups for conditional expressions and full-expression boundaries.

- Important symbols: `emitCXXTemporary`, `createCleanupActiveFlag`, `initFullExprCleanupWithFlag`, `FullExprCleanupScope::{FullExprCleanupScope, exit}`, `EHScopeStack::{allocate,deallocate,pushCleanup,popCleanup,requiresCatchOrCleanup}`, `deactivateCleanupBlock`, `popCleanupBlock`, `popCleanupBlocks`.
- Key mechanism: ternary expressions are detected by `ConditionalEvaluationFinder`; only those create deferred conditional cleanups. Logical `&&/||` are explicitly documented as handled elsewhere.
- Cleanup-region model: `pushCleanup` constructs `cir::CleanupScopeOp` with body and cleanup regions; `popCleanupBlock` fills cleanup region later and conditionally guards it with an active flag when early exits can branch through the cleanup.
- Hoisting logic: `hoistAllocaOutOfCleanupScope` moves allocas and cast chains out of a cleanup body region so sibling cleanup regions can legally reference them.
- Dependencies: `CIRGenFunction`, `EHCleanupScope` from the header, CIR ops `CleanupScopeOp`, `IfOp`, `YieldOp`, plus language options for exception-enabled vs normal-only cleanup kinds.
- Integration role: shared infrastructure underneath local-variable destruction, temporaries, catch/end-catch cleanup, coroutine delete cleanup, and constructor/destructor EH cleanup paths.
- Risks: several semantics differ from classic CFG-based cleanup lowering and rely on structured-control-flow postpasses; correctness depends on later flattening/canonicalization. There are NYI gaps for lifetime markers and SEH-related cleanup behavior.
- Study notes: `popCleanupBlock` is the core routine to read slowly; it explains CIR’s structured equivalent of classic “branch-through cleanup” logic.
