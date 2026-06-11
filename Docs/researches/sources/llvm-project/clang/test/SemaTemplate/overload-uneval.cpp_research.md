# Research: sources/llvm-project/clang/test/SemaTemplate/overload-uneval.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/overload-uneval.cpp`
Positive regression that overload resolution remains unevaluated in certain contexts. `Wibble<T>::It::operator B*()` relies on `concrete` containing an invalid-looking array bound expression that should not be instantiated merely by using `operator!=`. Integration role is preventing premature instantiation from overload resolution.
