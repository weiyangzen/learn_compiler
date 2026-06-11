# Research: sources/llvm-project/clang/test/Modules/cxx20-module-file-info-macros.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx20-module-file-info-macros.cpp`
Purpose: checks `-module-file-info` reports macro definitions for header units but not for named modules. Key macros: `FOO`, `CONSTANT`, `FUNC_Macro`, `REDEFINE`. Role: metadata inspection regression. Risk: macro undef/redefine behavior is part of expected output.
