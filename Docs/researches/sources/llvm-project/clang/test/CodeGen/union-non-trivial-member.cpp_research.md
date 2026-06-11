# Research: sources/llvm-project/clang/test/CodeGen/union-non-trivial-member.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/union-non-trivial-member.cpp`
Purpose: checks synthesized constructors for unions with default member initializers and non-trivial members in C++17. Symbols `non_trivial_constructor`, `UnionInt`, `UnionNonTrivial`, `UnionNonTrivialEqualInit`, and `f` show whether the chosen active member is stored or constructed; risk is missing or wrong implicit ctor generation.
