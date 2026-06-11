# Research: sources/llvm-project/clang/test/Parser/stmt-attributes.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/stmt-attributes.cpp`
- Purpose: C++ counterpart for statement attributes, especially `nomerge`.
- Key details: rejects `nomerge` on a class template, accepts it on a member call and a lambda expression statement, and allows empty attribute lists on a `try` block.
- Integration/risk/study notes: confirms statement attributes compose with C++ expressions and exceptions syntax.
