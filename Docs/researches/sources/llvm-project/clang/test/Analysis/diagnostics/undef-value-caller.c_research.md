# Research: sources/llvm-project/clang/test/Analysis/diagnostics/undef-value-caller.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/undef-value-caller.c`
Caller that leaves `x` uninitialized after invoking a harmless header function. It verifies plist emission includes the header’s file ID and does not crash when the bug is in the caller.
