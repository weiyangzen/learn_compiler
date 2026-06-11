# Research: sources/llvm-project/clang/test/SemaTemplate/ms-class-specialization-duplicate.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/ms-class-specialization-duplicate.cpp`
Focused MS-compatibility test for duplicate explicit instantiations seen through a typedef alias. `template class A<int>;` followed by `template class A<TInt>;` should warn and ignore the duplicate as a Microsoft extension. Integration role is driver/Sema compatibility for canonicalized template arguments.
