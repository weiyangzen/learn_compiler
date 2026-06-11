# Research: sources/llvm-project/clang/test/OpenMP/omp_with_loop_pragma.c

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/omp_with_loop_pragma.c`
- Purpose: ensures `#pragma clang loop vectorize(disable)` still lowers into loop metadata when stacked with `#pragma omp parallel for`.
- Key configuration: compiled both with and without `-fopenmp`; `-femit-all-decls -disable-llvm-passes` preserves raw metadata.
- Important symbols: single `sub` loop; check looks for `!"llvm.loop.vectorize.width", i32 1`.
- Dependencies/integration: validates coexistence of OpenMP loop outlining and Clang loop-hint metadata propagation.
- Risks/study notes: narrow test, but useful for debugging pragma ordering and metadata loss during outlining.
