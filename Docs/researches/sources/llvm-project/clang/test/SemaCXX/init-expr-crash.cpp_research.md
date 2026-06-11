# Research: sources/llvm-project/clang/test/SemaCXX/init-expr-crash.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/init-expr-crash.cpp`
Purpose: regression for crashes while materializing exception specs/default initialization in templates with invalid member initializers. Symbols/config: templates `A`, `B`, and `X`, with undeclared `UNDEFINED`, invalid `sizeof(B<char>::tab)`, and nested initializer list `a[1][1] = {n}`. Dependencies/integration: error-recovery test during template parsing/instantiation. Risks/study: this is mostly about avoiding secondary crashes after primary initializer errors.
