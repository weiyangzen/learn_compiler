# Research: sources/llvm-project/clang/test/SemaCXX/visibility.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/visibility.cpp`
Purpose: minimal check that a templated static data member can carry `visibility("hidden")` and be referenced. Symbols are `test1::C2<T>::p` and `f()`. Integration role is attribute attachment on template static members; study note: the test is intentionally tiny because only parsing/sema acceptance matters here.
