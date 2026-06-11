# Research: sources/llvm-project/clang/test/Modules/declare-use-textual.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/declare-use-textual.cpp`
Purpose: decluse check for textual headers, where `textual.h` indirectly includes `a.h` from an undeclared direct dependency. Role: textual-header validation regression. Risk: behavior can be disabled with `-fno-modules-validate-textual-header-includes`.
