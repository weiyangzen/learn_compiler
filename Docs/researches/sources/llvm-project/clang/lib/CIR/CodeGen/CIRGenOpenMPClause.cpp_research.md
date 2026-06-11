# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenMPClause.cpp

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenMPClause.cpp`
- Purpose: lowers a small subset of OpenMP clauses onto MLIR OpenMP ops.
- Important symbols:
  - `OpenMPClauseCIREmitter<OpTy>` is a `ConstOMPClauseVisitor`.
  - `VisitOMPProcBindClause` is the only implemented clause visitor here; for `mlir::omp::ParallelOp` it maps Clang proc-bind enums to MLIR clause enums.
  - `CIRGenFunction::emitOpenMPClauses` sets insertion on the target op and dispatches the visitor.
- Dependencies: Clang OpenMP AST clause classes, `CIRGenFunction`, MLIR OpenMP dialect.
- Integration role: clause attachment layer used by directive emitters such as `emitOMPParallelDirective`.
- Risks:
  - Anything other than `proc_bind` falls back to `errorNYI`.
  - Even `proc_bind` is only supported for `ParallelOp`; other directive kinds explicitly reject it.
- Study notes: this file is intentionally narrow. The explicit template instantiation at the end shows current supported op coverage is only `mlir::omp::ParallelOp`.
