# Research: sources/llvm-project/clang/test/Analysis/diagnostics/track_subexpressions.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/track_subexpressions.cpp`
Diagnostic-provenance test for subexpressions. It tracks `UINT8_MAX` through a helper return into an overflowing shift, then tracks array indices returned from helper functions and loop-controlled writes to show uninitialized element use at a specific index.
