# Research: sources/llvm-project/clang/test/SemaCXX/diagnose_if-ext.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/diagnose_if-ext.cpp`
Purpose: confirms `diagnose_if` is treated as a Clang extension under `-Wpedantic`. Symbols are overloaded `foo` declarations using GNU attribute spelling. Integration role: warning-policy check for extension diagnostics; risk is only language-extension reporting.
