# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-distribute-parallel-for.c

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-distribute-parallel-for.c`
Purpose: same matrix as above for `distribute parallel for` without SIMD. Important symbols are `OMPDistributeParallelForDirective` and the same capture/loop-shape checks across one, two, and three nested loops with collapse clauses. Integration role: isolates the AST produced by the `distribute+parallel for` combination so it can be compared against the `simd` and plain `distribute` forms. Risks/study notes: exact source locations on the final `DeclRefExpr`s differ slightly from sibling tests, which makes FileCheck updates easy to get wrong.
