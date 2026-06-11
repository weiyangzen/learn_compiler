# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-parallel-master-XFAIL.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-parallel-master-XFAIL.c`
Purpose: XFAIL-style regression around misparsed `#pragma omp parallel master` under OpenMP 5.0. Config is notable: `-fopenmp-version=50`, stderr redirected into `FileCheck`, and `REQUIRES: broken-PR41022`, tying the test to a known bug report. Important outputs are the warnings that extra tokens after `#pragma omp parallel` are ignored, plus the dumped `OMPParallelDirective` instead of a dedicated `parallel master` node. Integration role: records current broken behavior so future fixes can deliberately change both diagnostics and AST shape. Risks/study notes: because it asserts buggy behavior, it must be revisited when PR41022 is fixed; the anonymous/unnamed context spelling is also easy to churn.
