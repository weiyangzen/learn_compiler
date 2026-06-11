# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-add-overflow.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-add-overflow.c`
Purpose: verifies signed and unsigned add-overflow traps are annotated with artificial trap-message subprograms, with detailed vs basic reason modes. Important symbols are `sadd_overflow`, `add_overflow`, and `-fsanitize-debug-trap-reasons=basic`. Integration is UBSan trap reason naming in debug info; risk is message string churn.
