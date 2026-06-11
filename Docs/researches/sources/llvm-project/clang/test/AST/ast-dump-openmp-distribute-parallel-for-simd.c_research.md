# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-distribute-parallel-for-simd.c

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-distribute-parallel-for-simd.c`
Purpose: AST regression for combined `distribute parallel for simd` loops with varying nesting and `collapse`. Important nodes are `OMPDistributeParallelForSimdDirective`, `OMPCollapseClause`, nested `ForStmt`s, and the extra implicit params `.global_tid.`, `.bound_tid.`, `.previous.lb.`, `.previous.ub.`, and `__context` that show combined-dispatch lowering. Integration role: documents how Clang captures enclosing loop bounds from parameters and duplicates loop vars inside the captured region. Risks/study notes: useful comparison point against the non-`simd`, non-`parallel`, and plain `for simd` tests; the exact implicit parameter set is the main moving target.
