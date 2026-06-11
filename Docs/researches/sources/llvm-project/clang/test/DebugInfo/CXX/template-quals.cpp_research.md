# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template-quals.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-quals.cpp`
Confirms template member function parameter types preserve nested qualifiers: `const char *` and `const basic_string<char>&` inside `basic_string<_CharT>::assign`. It is a compact template-type spelling test that also checks scope/line attribution of the member function.
