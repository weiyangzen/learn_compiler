# Research: sources/llvm-project/clang/test/OpenMP/split_templates.cpp

Source group: `group-005917-82085aeab671`
Grouped report: `Docs/researches/groups/group-005917-82085aeab671_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_templates.cpp`
Purpose: regression test for OpenMP 6.0 `#pragma omp split` on templated loops, separating dependent AST behavior from explicit-instantiation LLVM emission. Important symbols/config: `dep_split<T>`, `body(int)`, `TEST_DEP` vs `TEST_INST`, `-fopenmp-version=60`; `FileCheck` expects `OMPSplitDirective` in AST and `.split.iv` plus `@body` call in IR. Dependencies: Clang cc1 AST/LLVM pipelines and OpenMP parsing/lowering. Integration role: proves template-dependent constructs defer transformation until instantiation, then lower to split IV codegen. Risks/study notes: catches premature semantic rewriting in dependent contexts and missing codegen on explicit instantiation.
