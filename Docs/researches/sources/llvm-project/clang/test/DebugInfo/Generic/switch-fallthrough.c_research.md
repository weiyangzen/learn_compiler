# Research: sources/llvm-project/clang/test/DebugInfo/Generic/switch-fallthrough.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/switch-fallthrough.c`
Purpose: checks branch locations around a `switch` fallthrough/default boundary stay attached to the right case line. Important symbol is `test(int num)` with `case 10:` and checked `LOC`. Integration is switch lowering with fallthrough and standalone debug; risk is CFG restructuring altering branch placement.
