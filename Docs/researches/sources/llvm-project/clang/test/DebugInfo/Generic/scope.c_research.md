# Research: sources/llvm-project/clang/test/DebugInfo/Generic/scope.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/scope.c`
Purpose: checks lexical blocks are created for same-named loop vars under full debug, but suppressed for `-gmlt`/`line-directives-only`. Important symbols are two `for (int i...)` loops in `main`. Integration is scope construction gated by debug-info kind; risk is over/under-generation of lexical blocks.
