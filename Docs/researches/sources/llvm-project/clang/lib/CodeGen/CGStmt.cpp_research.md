# Research: sources/llvm-project/clang/lib/CodeGen/CGStmt.cpp

Source group: `group-004885-e7a8fc7aea15`
Grouped report: `Docs/researches/groups/group-004885-e7a8fc7aea15_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGStmt.cpp`
- Purpose: main statement-to-LLVM-IR emitter for Clang CodeGen. It handles statement dispatch, CFG construction, debug locations, profiling/likelihood metadata, cleanup-aware control flow, inline asm lowering, captured statements, and convergence-token support.
- Important symbols and subsystems:
  - Top-level dispatch:
    - `EmitStmt` routes by `StmtClass`, short-circuiting “simple” statements via `EmitSimpleStmt`.
    - `EmitStopPoint` emits debug locations.
  - CFG/control flow:
    - `EmitBlock`, `EmitBranch`, `EmitBlockAfterUses`, `SimplifyForwardingBlocks`.
    - Label machinery: `getJumpDestForLabel`, `EmitLabel`, `EmitLabelStmt`, lexical rescoping for cleanup-aware gotos.
    - Loop/switch state is tracked with stacks like `BreakContinueStack`, `LoopStack`, `ConvergenceTokenStack`.
  - Structured statements:
    - `EmitIfStmt`, `EmitWhileStmt`, `EmitDoStmt`, `EmitForStmt`, `EmitCXXForRangeStmt`, `EmitSwitchStmt`.
    - Constant-folding shortcuts avoid emitting dead branches/switch arms when safe.
    - Likelihood/profile handling combines explicit attributes with PGO counts and loop metadata.
    - `checkIfLoopMustProgress` and `hasEmptyLoopBody` manage `mustprogress` assumptions.
  - Returns and cleanup-aware exits:
    - `EmitReturnStmt`, `EmitReturnOfRValue`, `SaveRetExprRAII`.
    - NRVO, indirect returns, references, aggregates, Swift async musttail special case.
  - Deferred execution:
    - `EmitDeferStmt` plus `EmitDeferredStatement` cleanup object; notable for preserving/restoring `NormalCleanupDest` to avoid nested-cleanup corruption.
  - Inline assembly:
    - Constraint parsing/validation: `GetOutputAndInputConstraints`.
    - Lowering helpers: `HandleOutputConstraints`, `HandleInputConstraints`, `HandleLabels`, `HandleClobbers`, `HandleMSStyleAsmBlob`, `EmitAsmStmt`, `EmitAsmStores`, `UpdateAsmCallInst`.
    - Supports GCC asm, MS asm, `asm goto`, clobbers, target-specific type adjustment, source-location metadata, and HIPStdPar fallback.
  - Captured statements:
    - `InitCapturedStruct`, `EmitCapturedStmt`, `GenerateCapturedStmtArgument`, `GenerateCapturedStmtFunction`.
    - Builds outlined helper functions and marshals captured variables/VLA sizes/`this`.
  - Convergence:
    - `getConvergenceToken`, `getOrEmitConvergenceEntryToken`, `emitConvergenceLoopToken`, `addConvergenceControlToken`.
- Dependencies/configuration:
  - Strongly coupled to `CodeGenFunction`, `CodeGenModule`, `CGDebugInfo`, `CodeGenPGO`, OpenMP/OpenACC runtimes, target hooks, LLVM IRBuilder/instructions/metadata.
  - Behavior is gated by many language/codegen options visible here: OpenMP/OpenMPSimd, C++ assumptions, optimization level, PGO, MC/DC coverage, finite-loops policy, EH async, HIPStdPar, stack-clash protector, convergence-token emission.
- Integration role:
  - This file is a central execution engine for CodeGen. It translates AST statement semantics into LLVM basic blocks and instructions while preserving debug, profile, EH cleanup, and target-specific invariants.
  - Many helper APIs assume consistent state from this file, especially insertion point validity, cleanup stacks, switch/loop stacks, and source-atom tracking.
- Risks:
  - Control-flow emission is stateful; missing `EnsureInsertPoint`, wrong cleanup scope handling, or stale stack state can silently corrupt later codegen.
  - Constant-folding optimizations for `if`/`switch` are guarded by label/decl checks; any omission there risks skipping required scope or label semantics.
  - Inline asm lowering is high risk because constraint parsing, type adjustment, tied operands, and clobbers all interact with target hooks and ABI details.
  - `EmitDeferredStatement` documents a subtle cleanup-slot hazard; changes around cleanup emission can easily reintroduce misbranching bugs.
  - Loop/switch profiling and likelihood metadata are accumulated incrementally; count mismatches are asserted late and can be hard to debug.
- Study notes:
  - Read this as several subsystems rather than one function dump: statement dispatch, loop/switch CFG, return paths, asm lowering, captured statements.
  - The long comments around `_Defer`, bit-by-bit switch folding, and loop condition stepping explain not just implementation but debugger/profile constraints that shape the CFG.
