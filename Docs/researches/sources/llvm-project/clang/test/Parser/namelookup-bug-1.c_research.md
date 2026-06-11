# Research: sources/llvm-project/clang/test/Parser/namelookup-bug-1.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/namelookup-bug-1.c`
- Purpose: regression that a typedef name and an incomplete `struct` tag with the same identifier coexist correctly.
- Key details: `typedef int Object;`, `struct Object *pp;`, and `Object staticObject1;` should all parse with no diagnostics.
- Integration/risk/study notes: classic C tag vs ordinary identifier namespace separation.
