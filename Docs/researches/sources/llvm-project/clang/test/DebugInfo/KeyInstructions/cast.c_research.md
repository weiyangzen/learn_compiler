# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/cast.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/cast.c`
Purpose: verifies when a cast is a key-instruction backup, its operand load joins the same atom group. Important symbols are global `g` and local `int a = g;`. Integration is key-instruction ranking across load-cast-store chains; risk is ranking policy drift.
