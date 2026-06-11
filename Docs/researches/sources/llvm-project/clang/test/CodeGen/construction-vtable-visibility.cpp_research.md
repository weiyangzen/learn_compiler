# Research: sources/llvm-project/clang/test/CodeGen/construction-vtable-visibility.cpp

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/construction-vtable-visibility.cpp`
- Purpose: verifies construction vtables for a diamond/virtual inheritance hierarchy inherit hidden visibility under `-fvisibility=hidden`.
- Important symbols/configuration: `Base`, `Parent1`, `Parent2`, `Child`, and `test()` constructing `Child`; checks `_ZTC...` symbols are `linkonce_odr hidden unnamed_addr constant`.
- Dependencies/integration/risk/study notes: C++ ABI visibility test, important for shared-library symbol hygiene; narrow but ABI-sensitive.
