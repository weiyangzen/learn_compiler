# Research: sources/llvm-project/clang/test/DebugInfo/CXX/cxx0x.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/cxx0x.cpp`
Purpose: no-crash coverage for C++11 `auto` and `decltype` in templates under limited debug info. Key symbols are `PR9414::f`, `PR13570::A<T>::f`, and explicit instantiation `A<int>`. Integration is DI resilience to modern type deduction constructs.
