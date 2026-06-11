# Research: sources/llvm-project/clang/test/Parser/nullability.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/nullability.c`
- Purpose: feature/extension checks for `_Nonnull` parsing in C.
- Key details: `_Nonnull int *ptr;` warns as a Clang extension unless the diagnostic is suppressed with pragmas; `__has_feature`/`__has_extension` macros for nullability and nullability-on-arrays are validated.
- Integration/risk/study notes: mostly parser feature exposure and diagnostic control.
