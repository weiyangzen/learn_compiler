# Research: sources/llvm-project/clang/test/Analysis/diagnostics/report-issues-within-main-file.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/report-issues-within-main-file.cpp`
Tests `report-in-main-source-file=true` with direct main-file bugs, calls into buggy headers, main-file wrappers, and macro-triggered header calls. The main study point is which path fragments remain when diagnostics are collapsed toward the main source file.
