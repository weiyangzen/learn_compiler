# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/multi-func.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/multi-func.c`
Purpose: asserts `atomGroup` numbering resets per function, not globally across a translation unit. Important symbols are `a`, `b`, and their distinct `!DISubprogram` scopes with both starting at atom group 1. Risk/study: catches state leakage in debug-info generation across function boundaries.
