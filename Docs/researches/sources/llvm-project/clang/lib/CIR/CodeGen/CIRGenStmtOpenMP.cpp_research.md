# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenStmtOpenMP.cpp

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenStmtOpenMP.cpp`
- Purpose: placeholder-heavy OpenMP directive lowering file, with real support only for a small subset.
- Important symbols:
  - Implemented:
    - `emitOMPParallelDirective` creates `mlir::omp::ParallelOp`, emits clauses, and lowers the captured body.
    - `emitOMPBarrierDirective` emits `mlir::omp::BarrierOp`.
  - Nearly every other `emitOMP*Directive` reports `errorNYI`.
- Dependencies: `CIRGenBuilder`, `CIRGenFunction`, MLIR OpenMP dialect, Clang OpenMP stmt AST, clause emission from `CIRGenOpenMPClause.cpp`.
- Integration role: directive dispatcher target for `CIRGenStmt.cpp` when it encounters OpenMP statements.
- Risks:
  - OpenMP coverage is very incomplete despite the broad switch coverage in `emitStmt`.
  - `emitOMPParallelDirective` explicitly rejects cancel/task-reduction support.
  - The code depends on captured-statement semantics and assumes special handling instead of generic captured-stmt lowering.
- Study notes: current practical OpenMP support in this subset is “parallel with limited clauses” plus barrier; everything else is scaffolding.
