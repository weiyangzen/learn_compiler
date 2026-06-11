# Research: sources/llvm-project/clang/test/Modules/reserved-names-system-header-1.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/reserved-names-system-header-1.cpp`
Purpose: ensures reserved-module-name diagnostics are suppressed inside a system header context. Important configuration is line directives entering/leaving a system header around `export module std;`. Integration role is context-sensitive diagnostic suppression.
