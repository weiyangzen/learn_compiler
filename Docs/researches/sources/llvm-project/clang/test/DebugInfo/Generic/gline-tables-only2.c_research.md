# Research: sources/llvm-project/clang/test/DebugInfo/Generic/gline-tables-only2.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/gline-tables-only2.c`
Purpose: complementary check that minimal debug modes still emit compile unit, file, subprogram, and line locations. Key symbol is trivial `main`. Integration is lower-bound metadata contract for reduced debug modes; risk is over-pruning.
