# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/generated-funcs.c

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/generated-funcs.c`
- Purpose: checks that clang-generated OpenMP helper functions receive `CHECK` lines when appropriate.
- Important symbols/configuration: global array `A[size]`, OpenMP parallel loops in both `main` and `foo`, and separate `OMP` vs `NOOMP` runs.
- Dependencies/integration: relies on OpenMP lowering producing extra IR functions.
- Risks/study notes: good study case for diffing generated helper emission between OpenMP-enabled and normal compilation.
