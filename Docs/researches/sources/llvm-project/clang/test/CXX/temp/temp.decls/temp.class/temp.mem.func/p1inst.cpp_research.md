# Research: sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.mem.func/p1inst.cpp

Source group: `group-005098-b87fb3ecdea2`
Grouped report: `Docs/researches/groups/group-005098-b87fb3ecdea2_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.mem.func/p1inst.cpp`
- Purpose: instantiation-time diagnostic test for out-of-line member function templates of class templates.
- Key symbols: `X0<T,U>::f(T*, const U&)`, overload `f(T*)`, and instantiations with `float` vs `void`. Integration role is deferred checking of member definitions until used; risk/study: void instantiation produces two independent errors from dereference and assignment.
