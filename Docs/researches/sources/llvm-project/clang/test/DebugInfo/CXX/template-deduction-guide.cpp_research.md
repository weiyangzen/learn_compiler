# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template-deduction-guide.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-deduction-guide.cpp`
Regression test that deduced class template specialization (`S s1(42)`) and explicit specialization (`S<int> s2(42)`) share the same emitted debug type without crashing. It covers CTAD interaction with global variable debug info.
