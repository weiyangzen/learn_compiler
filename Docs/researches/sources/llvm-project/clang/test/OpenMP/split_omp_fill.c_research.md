# Research: sources/llvm-project/clang/test/OpenMP/split_omp_fill.c

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_omp_fill.c`
Focused syntax/AST/IR test for the canonical `counts(3, omp_fill)` form. `foo(int n)` is checked in ast-print, ast-dump, and LLVM IR to ensure `OMPSplitDirective` and `OMPCountsClause` are preserved and IR uses two partitions with the first ending at 3. Dependencies are parser, AST representation, and codegen. Risk is loss of `omp_fill` marker information between parse and lowering.
