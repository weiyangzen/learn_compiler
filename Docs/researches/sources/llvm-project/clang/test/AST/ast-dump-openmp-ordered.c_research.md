# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-ordered.c

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-ordered.c`
Purpose: covers both plain `ordered` regions and ordered clauses on `omp for`, including `depend(source)` in the OpenMP 5 ordered-depend form. Important symbols are `OMPOrderedDirective`, `OMPOrderedClause` with and without an integer argument, and `OMPDependClause` attached to the standalone ordered directive inside the loop body. Integration role: verifies that Clang distinguishes a captured ordered block from ordered metadata on a worksharing loop. Risks/study notes: the `depend(source)` case is the most semantically interesting one and likely the first to break if ordered-depend AST modeling changes.
