# Research: sources/llvm-project/clang/test/Sema/sign-compare-enum.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/sign-compare-enum.c`
`-Wsign-compare` behavior for enums with only nonnegative values vs enums containing negatives, across Linux/Windows and C/C++. The target-dependent nuance is that Windows C treats positive enums as `int`, so some unsigned comparisons warn there. Integration role is enum signedness modeling.
