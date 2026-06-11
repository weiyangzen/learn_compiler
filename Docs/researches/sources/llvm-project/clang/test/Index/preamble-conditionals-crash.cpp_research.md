# Research: sources/llvm-project/clang/test/Index/preamble-conditionals-crash.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/preamble-conditionals-crash.cpp`
Purpose: regression test for preamble reparse around macro expansion inside conditional structure, specifically to avoid crashes. The file defines `FOO` as `int aba;` and expands it in the guarded region.

Important symbols/configuration: `CINDEXTEST_EDITING=1`, `-test-load-source-reparse 5`, `macro expansion=FOO`, and `VarDecl=aba`. Dependencies are preamble conditional tracking, macro-expansion indexing, and reparse stability. Risk is stale preamble boundaries causing either crashes or lost macro-origin extents.

Study notes: the `CHECK` confirms both the macro expansion cursor and the synthesized variable declaration remain visible after reparses.
