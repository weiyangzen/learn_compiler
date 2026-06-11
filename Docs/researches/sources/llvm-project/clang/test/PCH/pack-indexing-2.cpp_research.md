# Research: sources/llvm-project/clang/test/PCH/pack-indexing-2.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pack-indexing-2.cpp`
Purpose: validates C++2c pack indexing syntax in a split-file PCH flow. `GH172464.h` defines `_TypeInfo` with `type = Ts...[id]`, instantiates `TypeInfo::type<0> a`, and the source reuses the same alias from the PCH. Risk is pack-indexing AST nodes not serializing or re-binding correctly.
