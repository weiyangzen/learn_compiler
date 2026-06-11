# Research: sources/llvm-project/clang/test/PCH/pack_indexing.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pack_indexing.cpp`
Purpose: broader C++2c pack indexing coverage through PCH, with both type and value packs. Important symbols are `Type<I, U...> = U...[I]`, `Var<I, V...> = V...[I]`, and `foo` returning `V...[I]`; `fn1` instantiates all three. Integration role is builtin syntax tree support in PCH and template instantiation modes.
