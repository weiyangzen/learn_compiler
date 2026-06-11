# Research: sources/llvm-project/clang/test/ExtractAPI/concept.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/concept.cpp`
Checks C++20 concept extraction, gated by `-std=c++20`, for `template<typename T> concept Foo = true;`. Important assertions are concept kind `c++.concept`, precise ID `c:@CT@Foo`, generic parameter emission in `swiftGenerics`, and declaration fragments that omit the initializer expression; integrated via normalized JSON diff. Risk: this only covers declaration-form serialization, not constrained uses or complex concept expressions.
