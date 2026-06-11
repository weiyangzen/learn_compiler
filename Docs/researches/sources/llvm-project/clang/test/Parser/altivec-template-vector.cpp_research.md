# Research: sources/llvm-project/clang/test/Parser/altivec-template-vector.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/altivec-template-vector.cpp`
Purpose: C++ companion for `vector` contextual parsing. A template class named `vector` coexists with `vector int v = {0};` and `vector<int> vi = {0};`, proving the parser distinguishes the AltiVec keyword form from template-id usage. Risk is contextual keyword ambiguity.
