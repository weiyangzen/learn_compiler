# Research: sources/llvm-project/clang/test/Analysis/diagnostics/macro-null-return-suppression.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/macro-null-return-suppression.cpp`
Tests selective suppression when null originates from macro-expanded expressions. It suppresses some macro-returned-null path notes, but deliberately keeps reports when the bug is inside the macro itself or after an unrelated reassignment to the same variable.
