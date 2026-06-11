# Research: sources/llvm-project/clang/test/DebugInfo/Generic/null-sanitizer-debug-info-regression.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/null-sanitizer-debug-info-regression.cpp`
Purpose: compile-only regression ensuring null-sanitizer debug annotation does not crash on defaulted-reference constructor args and global initialization. Important symbols are `struct foo` and global `foo(0,0)`. Integration is sanitizer + C++ initialization path robustness; risk is crash recurrence, not semantic mismatch.
