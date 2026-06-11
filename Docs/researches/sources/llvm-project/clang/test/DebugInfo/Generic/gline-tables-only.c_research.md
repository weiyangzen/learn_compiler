# Research: sources/llvm-project/clang/test/DebugInfo/Generic/gline-tables-only.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/gline-tables-only.c`
Purpose: confirms `line-tables-only` and `line-directives-only` suppress variable/type debug info. Important symbols are examples `global`, `constCharPtrArray`, `struct S`, `enum E`, and local `r/s/e`. Integration is debug-info-kind gating; risk is accidental leakage of richer metadata.
