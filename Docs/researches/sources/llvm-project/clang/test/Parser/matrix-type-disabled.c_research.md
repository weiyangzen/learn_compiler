# Research: sources/llvm-project/clang/test/Parser/matrix-type-disabled.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/matrix-type-disabled.c`
- Purpose: confirms matrix types are disabled by default.
- Key details: `__has_extension(matrix_types)` must be false, and a `matrix_type(5, 5)` typedef emits the feature-gate diagnostic.
- Integration/risk/study notes: straightforward extension gating.
