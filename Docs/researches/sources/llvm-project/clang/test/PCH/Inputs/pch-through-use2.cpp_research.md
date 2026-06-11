# Research: sources/llvm-project/clang/test/PCH/Inputs/pch-through-use2.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through-use2.cpp`
Purpose: second hdrstop consumer calling `through4(0)` with no visible include in the file. Dependencies/integration: tests declaration reachability through precompiled state. Risk/study note: good for catching missing transitive PCH imports.
