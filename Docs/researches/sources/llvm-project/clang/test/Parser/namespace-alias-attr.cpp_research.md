# Research: sources/llvm-project/clang/test/Parser/namespace-alias-attr.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/namespace-alias-attr.cpp`
- Purpose: ensures attributes are not allowed on namespace aliases.
- Key details: `namespace B __attribute__((static)) = A;` is rejected directly.
- Integration/risk/study notes: tiny declaration-placement rule.
