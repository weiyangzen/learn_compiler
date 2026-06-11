# Research: sources/llvm-project/clang/test/OpenMP/openmp_non_c_directives.c

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/openmp_non_c_directives.c`
- Purpose: confirms Clang C frontend rejects Fortran-only OpenMP directive spellings.
- Key configuration: plain `-fopenmp -verify`.
- Important symbols: `allocators`, `do`, `end workshare`, `workshare`, and `parallel workshare`.
- Dependencies/integration: directive keyword table and language-mode filtering.
- Risks/study notes: `parallel workshare` is notable because it downgrades to “extra tokens ignored” after recognizing `parallel`.
