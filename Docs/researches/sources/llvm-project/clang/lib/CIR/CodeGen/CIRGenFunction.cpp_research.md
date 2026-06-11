# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenFunction.cpp

Source group: `group-004862-81206c82d46d`
Grouped report: `Docs/researches/groups/group-004862-81206c82d46d_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenFunction.cpp`

Purpose: per-function CIR codegen state and orchestration. This file owns function setup/teardown, source-location synthesis, lexical-scope cleanup behavior, parameter/return-slot setup, function body generation, VLA bookkeeping, and generic lvalue/pseudo-object helpers.

Important symbols/configuration:
- `CIRGenFunction`: constructor wires module/builder/type cache and EH stack; most methods here are lifecycle/state utilities rather than direct expression lowering.
- Type/evaluation helpers:
  - `getEvaluationKind(QualType)`: classifies AST types into scalar/complex/aggregate for CIR generation.
  - `convertType`, `convertTypeForMem`, `getLoc(SourceLocation/SourceRange)`.
- Constant-fold/label helpers:
  - `containsLabel`, `constantFoldsToBool`, `constantFoldsToSimpleInteger`.
- Scope/return management:
  - `LexicalScope::cleanup`, `emitReturn`, `emitImplicitReturn`, `getClosestTryParent`.
  - Handles return-block emission, cleanup-scope popping, region-aware `cir.yield`, and non-void fallthrough policy (`trap`/`unreachable`/`return`) based on language and codegen options.
- Prolog/function generation:
  - `emitFunctionProlog`, `startFunction`, `finishFunction`, `generateCode`.
  - Sets up allocas/symbol table for params, return slot, implicit-return-zero init, C++ implicit `this`, lambda captures, variably modified types, and special function-body paths.
- C++ special-member handling:
  - `emitConstructorBody`, `emitDestructorBody`, plus ABI-driven `buildFunctionArgList`.
- Misc lowering utilities:
  - `emitLValue` dispatcher for many AST classes.
  - `emitNullInitialization`, `emitArrayLength`, `instantiateIndirectGotoBlock`, `emitAlignmentAssumption`, `emitVariablyModifiedType`, `getVLASize`, `getVLAElements1D`, `emitVAListRef`.
  - `emitPseudoObjectExpr` underlies `emitPseudoObjectRValue/LValue`.

Dependencies:
- Internal CIR pieces: `CIRGenModule`, `CIRGenCXXABI`, `CIRGenCall`, `CIRGenValue`, cleanup/EH machinery, builder/type cache/runtime hooks.
- Clang AST and ABI-facing classes: `FunctionDecl`, `CXXMethodDecl`, ctor/dtor decls, `Stmt`, `Expr`, attrs, `GlobalDecl`, `LangOptions`.
- MLIR/CIR IR constructs: `cir::FuncOp`, `cir::ReturnOp`, `cir::CleanupScopeOp`, `cir::YieldOp`, `cir::BrOp`, `cir::IndirectBrOp`, `cir::TrapOp`, `cir::UnreachableOp`.

Integration role:
- This is the control center for lowering one function definition into a CIR `FuncOp`.
- Expression/statement emitters call back into it for typing, storage, source locations, cleanups, ABI hooks, and target-specific behavior.
- It mediates between Clang semantic models and CIR structural requirements: region-based scopes, explicit return slots, indirect goto block-address resolution, and function-level FP option state.

Risks:
- Many advanced/runtime-sensitive areas remain NYI: naked functions, sanitizer-heavy paths, debug info, several cleanup/try-body cases, vtable initialization, some ABI features (`this return`, `most derived return`), captured VLA handling, non-zero-initializable null init, and some array-length fallback cases.
- `getLoc` depends on valid source data or inherited `currSrcLoc`; invalid AST locations are tolerated but can degrade diagnostics/IR provenance.
- Cleanup logic is structurally subtle: `LexicalScope::cleanup` repositions insertion points across nested regions and patches terminators/yields. This is a likely hotspot for malformed-region bugs.
- `generateCode` verifies the function body before `finishFunction`; failures in late cleanup/finalization logic may not be caught by that earlier verification step.

Study notes:
- Read this as the companion to `CIRGenExprScalar.cpp`: that file emits scalar values, this file provides the per-function environment they depend on.
- The highest-value paths to trace are `generateCode -> startFunction -> emitFunctionBody -> finishFunction`, and `LexicalScope::cleanup`.
- For ABI/C++ behavior, `buildFunctionArgList`, `emitFunctionProlog`, constructor/destructor body emitters, and lambda `this`-capture handling are the key entry points.
- VLA support is localized and explicit here; `emitVariablyModifiedType` plus `getVLASize` explain how size expressions are cached and reused.
