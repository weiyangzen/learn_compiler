# Research: sources/llvm-project/clang/test/SemaTemplate/overloaded-functions.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/overloaded-functions.cpp`
Tests explicit template argument resolution among overloaded function templates with different parameter kinds. Anonymous-namespace `Foo` and global `Bar` each have `<bool, typename>` and `<int size>` overloads; `Foo<-1>()` / `Bar<-1>()` must select the `int` version and produce a negative-array diagnostic with proper instantiation note. Integration role is explicit-template-argument overload selection.
