# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-critical.c

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-critical.c`
Purpose: confirms `#pragma omp critical` dumps as an `OMPCriticalDirective` wrapping the following statement. Important configuration is the `-implicit-check-not=openmp_structured_block` FileCheck guard, which makes sure no extra structured-block artifact appears. Integration role: a minimal sanity test for one of the simplest structured OpenMP directives. Risks/study notes: low semantic coverage; mostly a printer/regression lock.
