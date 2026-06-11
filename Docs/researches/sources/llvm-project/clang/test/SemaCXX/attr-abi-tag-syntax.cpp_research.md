# Research: sources/llvm-project/clang/test/SemaCXX/attr-abi-tag-syntax.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-abi-tag-syntax.cpp`
Purpose: validates `abi_tag` syntax and redeclaration merging on namespaces and variables. Important cases are ignored tags on non-inline/anonymous namespaces and conflicting or added tags on `a1`/`a2`. Integration role is attribute merging plus C++ ABI surface.
