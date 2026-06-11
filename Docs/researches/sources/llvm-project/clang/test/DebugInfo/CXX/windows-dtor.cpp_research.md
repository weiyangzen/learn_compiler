# Research: sources/llvm-project/clang/test/DebugInfo/CXX/windows-dtor.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/windows-dtor.cpp`
Verifies a Windows vector deleting destructor thunk for `AB<int>` gets a line-0 `DILocation` in line-tables/directives-only modes. This is another compiler-generated thunk annotation test, specifically for templated multiple-inheritance destructors.
