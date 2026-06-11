# Research: sources/llvm-project/clang/lib/AST/StmtOpenMP.cpp

Source group: `group-004838-3e6c8a2cf7d0`
Grouped report: `Docs/researches/groups/group-004838-3e6c8a2cf7d0_research.md`

## `sources/llvm-project/clang/lib/AST/StmtOpenMP.cpp`
- Purpose: implements OpenMP executable-directive AST storage and constructors from `StmtOpenMP.h`, including generic child storage, loop-walk utilities, and the large family of directive-specific `Create`/`CreateEmpty` builders.
- Important symbols:
  - `OMPChildren` manages compact trailing storage for `OMPClause *` and `Stmt *`; `size`, `setClauses`, `getChildren`, and `Create*` centralize layout.
  - `OMPExecutableDirective::isStandaloneDirective()` special-cases target data-motion directives as standalone even though they carry synthetic empty structured blocks.
  - `OMPLoopBasedDirective::tryToFindNextInnerLoop`, `doForAllLoops`, and `doForAllLoopsBodies` walk canonical/perfect or imperfect loop nests and understand loop-transformation wrappers.
  - `OMPLoopDirective::getBody()` finds the innermost loop body via the generic traversal utilities.
  - Many directive constructors populate `HelperExprs` fields (`IterationVarRef`, bounds, counters, finals, distributed-loop combined fields, task-reduction refs, cancel flags, transformed stmt / preinits).
  - `OMPLoopTransformationDirective` and the canonical transformation subclasses dispatch through `StmtNodes.inc` macros to expose transformed statements and pre-init blocks.
- Dependencies/configuration: depends on `ASTContext`, LLVM OpenMP enums via `llvm::omp`, trailing-object allocation helpers, `StmtNodes.inc` macro expansion, and AST node types such as `OMPCanonicalLoop`, `OMPLoopTransformationDirective`, `ForStmt`, and `CXXForRangeStmt`.
- Integration role: this file is the main AST materialization layer for OpenMP directives. Sema can hand it validated clause lists, associated statements, and lowered helper expressions; later AST consumers get a uniform object layout regardless of directive family.
- Risks:
  - The constructor surface is repetitive and state-dense; missing one setter or using the wrong `numLoopChildren(...)` count would silently produce malformed directive nodes.
  - Loop-walk code assumes canonical loop shapes were already established; unexpected stmt kinds are handled with asserts, not recovery.
  - Transformation directives explicitly model dependent contexts where transformed loops may not yet exist; callers must interpret the `doForAllLoops` early-return behavior correctly.
- Study notes: group directives by storage pattern rather than by pragma spelling: simple executable directives, loop directives using `HelperExprs`, loop-transform directives with `TransformedStmt`/`PreInits`, and distribute/combined directives with extra combined-bound fields.
