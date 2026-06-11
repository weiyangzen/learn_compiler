# Research: sources/llvm-project/clang/lib/Sema/CoroutineStmtBuilder.h

Source group: `group-004960-3304d3d994b2`
Grouped report: `Docs/researches/groups/group-004960-3304d3d994b2_research.md`

## `sources/llvm-project/clang/lib/Sema/CoroutineStmtBuilder.h`
- Purpose: declaration of a builder that synthesizes the implicit statements making up a coroutine body.
- Important symbols:
  - `CoroutineStmtBuilder : public CoroutineBodyStmt::CtorArgs`: the builder directly populates constructor arguments for `CoroutineBodyStmt`.
  - Constructor captures `Sema &S`, `FunctionDecl &FD`, `sema::FunctionScopeInfo &Fn`, `Stmt *Body`.
  - State fields: `IsValid`, `Loc`, `ParamMovesVector`, `IsPromiseDependentType`, `PromiseRecordDecl`.
  - Public phases: `buildStatements()` and `buildDependentStatements()`.
  - Private builders: `makePromiseStmt`, `makeInitialAndFinalSuspend`, `makeNewAndDeleteExpr`, `makeOnFallthrough`, `makeOnException`, `makeReturnObject`, `makeGroDeclAndReturnStmt`, `makeReturnOnAllocFailure`.
- Dependencies and integration role:
  - Uses coroutine AST nodes (`StmtCXX.h`, `ExprCXX.h`), Sema internals, preprocessor, and declaration metadata.
  - Encapsulates the lowering of coroutine semantic requirements into synthesized AST statements after Sema has identified a coroutine function.
  - Split between normal and “promise dependent” construction suggests template/dependent-type staging.
- Risks / maintenance points:
  - Coroutine lowering is order-sensitive; the named helper methods imply a fixed construction sequence that likely mirrors language rules.
  - `IsPromiseDependentType` and `buildDependentStatements()` indicate deferred work when promise lookup/overload resolution cannot yet be finalized.
  - As a header-only view, exact invariants are not visible; callers must rely on `isInvalid()` after build steps.
- Study notes:
  - This file is mainly an interface map; the private method list is the most useful guide to coroutine body synthesis stages.
  - The inheritance from `CoroutineBodyStmt::CtorArgs` is a strong hint that the builder’s output is assembled directly into the final AST node rather than through many intermediate wrappers.
