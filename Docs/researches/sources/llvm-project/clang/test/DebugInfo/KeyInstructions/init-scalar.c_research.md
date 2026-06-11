# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-scalar.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/init-scalar.c`
Purpose: checks scalar initialization maps constants and computed expressions to key-instruction metadata in C and C++. Important symbols are local `A`, computed `add`, final store to `B`, and return atom. Risk/study: ensures expression computation and destination store share a source atom with rank ordering rather than becoming unrelated debug steps.
