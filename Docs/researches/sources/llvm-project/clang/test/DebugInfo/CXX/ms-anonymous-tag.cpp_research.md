# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ms-anonymous-tag.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-anonymous-tag.cpp`
Tests naming of anonymous structs under CodeView when they are exposed through typedefs or variables, expecting synthetic names like `<unnamed-type-test2>` and `<unnamed-type-test3>` while preserving `test1` for the typedef-backed case. The study value is in seeing how anonymous-tag naming depends on the nearest usable declarator.
