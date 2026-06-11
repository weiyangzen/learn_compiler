# Research: sources/llvm-project/clang/test/DebugInfo/Generic/limited.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/limited.c`
Purpose: confirms C `-flimit-debug-info` still emits a full definition of a used struct, since C lacks ODR guarantees. Important symbols are `struct foo {}` and pointer `f`. Integration is limited-debug policy differing between C and C++; risk is accidental forward-declaration emission.
