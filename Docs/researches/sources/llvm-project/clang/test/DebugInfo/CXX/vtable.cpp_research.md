# Research: sources/llvm-project/clang/test/DebugInfo/CXX/vtable.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable.cpp`
Pure smoke test for generating debug info for a class with 300 virtual methods and a global instance, marked XFAIL for MSVC-like targets. Its role is stress-testing large vtable/type emission, not checking specific metadata content.
