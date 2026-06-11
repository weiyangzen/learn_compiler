# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-split.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-split.c`
Purpose: targeted AST test for the newer OpenMP 6.0 `split` directive and `counts` clause. Config matters: `-fopenmp-version=60` and looser `FileCheck` patterns instead of full-line matching, likely because the feature is newer or the dump is less stable. Key symbols are `OMPSplitDirective`, `OMPCountsClause`, the integer literal `3`, a `<<<NULL>>>` placeholder, the `ForStmt`, and the call to `body(i)`. Integration role: ensures the parser/AST layer recognizes `counts(3, omp_fill)` and still attaches the loop body. Risks/study notes: coverage is shallow compared with older files, so semantic regressions beyond node presence could slip through.
