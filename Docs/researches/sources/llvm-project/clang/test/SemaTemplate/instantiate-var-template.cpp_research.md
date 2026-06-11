# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-var-template.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-var-template.cpp`
Validates variable template instantiation, constant evaluation, recursion, and malformed specializations in C++14 (`-std=c++1y`). Key symbols are `pi`, `tau`, `var`, instantiation-dependent `b<T> = a<sizeof(sizeof(f(T())))>`, invalid explicit specialization syntax in `PR24483`, recursive `g<B>`, and partial specialization insertion in `InvalidInsertPos`. Integration role is regression coverage for variable templates as first-class template entities; risks are mode-sensitive diagnostics and recursive-instantiation wording.
