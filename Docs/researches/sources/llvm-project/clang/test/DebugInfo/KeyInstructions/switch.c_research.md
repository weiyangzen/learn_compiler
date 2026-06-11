# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/switch.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/switch.c`
Purpose: checks `switch` lowering with assignment conditions, nested switches, and a C++ constant-folded init-statement switch still preserve key-instruction groups. Important symbols are the store to global `g`, switch dispatch branches, nested `B`, and C++ `const int C = 1`. Risk/study: comments note an unresolved design choice about whether the load should belong to the store or the switch branch.
