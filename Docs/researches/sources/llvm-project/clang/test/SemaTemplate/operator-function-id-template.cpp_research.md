# Research: sources/llvm-project/clang/test/SemaTemplate/operator-function-id-template.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/operator-function-id-template.cpp`
Positive test for template-ids on operator function names. It covers explicit specialization of `operator==`, global qualified calls `::operator==<0,int>`, and member operator template access via `a.template operator+<T>(x)` / `a.A::template operator+<T>(x)`. Integration role is parser/Sema correctness for operator-function-id templates, which are easy to mishandle in dependent contexts.
