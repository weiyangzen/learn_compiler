# Research: sources/llvm-project/clang/test/Sema/non-null-warning.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/non-null-warning.c`
- Purpose: checks nullability-specifier conflicts on redeclarations plus call-site/return-site warnings for `_Nonnull`.
- Key symbols: `foo*`, `ret_nonnull`, macro `SAFE_CALL`, and multi-line call to `foo4`.
- Integration/risk/study: mixes type-merging and flow-sensitive warning suppression in unevaluated/unreachable contexts.
