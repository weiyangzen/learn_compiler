# Research: sources/llvm-project/clang/test/DebugInfo/Generic/global-blocks-lines.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/global-blocks-lines.c`
Purpose: verifies global block invoke helpers do not get line info on frame-setup stores that exist only for debugging/runtime scaffolding. Important symbols are three global blocks `helloBlock`, `s_helloBlock`, `CP`. Integration is block helper emission and debug-location suppression on synthetic prologue stores; risk is noisy stepping if locations leak back in.
