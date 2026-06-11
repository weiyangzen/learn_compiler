# Research: sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/generated-funcs-regex.c

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/test/utils/update_cc_test_checks/Inputs/generated-funcs-regex.c`
- Purpose: exercises regex-based detection of compiler-generated function names without false positives from user identifiers.
- Important symbols/configuration: OpenMP target region plus user-declared `__test_offloading_42_abcdef_bar_l123` and local `somevar_abc123_`.
- Dependencies/integration: compiled with `-fopenmp`.
- Risks/study notes: specifically guards updater heuristics that classify names as compiler-generated.
