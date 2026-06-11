# Research: sources/llvm-project/clang/test/OpenMP/align_clause_global_codegen.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/align_clause_global_codegen.cpp`
Purpose: verifies how `#pragma omp allocate ... align(...)` affects global variable alignment in emitted IR. Important symbols are globals `foo_global*` and `foop_global*`; checks show larger requested alignment is honored, while too-small alignment falls back to the natural type alignment. Dependencies are only Clang global variable layout/codegen plus OpenMP allocate parsing. Risk/study note: it covers globals only, not runtime allocation paths.
