# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-for.c

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-for.c`
Purpose: baseline AST test for `#pragma omp for` with one to three nested loops and collapse levels. Key symbols are `OMPForDirective`, `OMPCollapseClause`, `CapturedStmt`, and captured parameter references tagged `refers_to_enclosing_variable_or_capture`. Integration role: acts as the simplest worksharing-loop reference point used implicitly by the richer combined-directive tests. Risks/study notes: like the other loop tests, it is mostly structural; semantic scheduling clauses are not covered here.
