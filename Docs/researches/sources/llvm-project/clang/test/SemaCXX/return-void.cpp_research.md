# Research: sources/llvm-project/clang/test/SemaCXX/return-void.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/return-void.cpp`
Straightforward negative test that `void` functions, constructors, and destructors must not return braced values. Symbols `f1`, template `f2`, `S`, and `ST<T>` cover ordinary, specialized, and templated member cases. Integration role is return-statement semantic checking; study note is that it specifically uses braced-init syntax rather than ordinary expressions.
