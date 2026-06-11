# Research: sources/llvm-project/clang/test/DebugInfo/Generic/no-inline-line-tables.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/no-inline-line-tables.c`
Purpose: verifies `-gno-inline-line-tables` adds the LLVM function attribute and prevents `inlinedAt` locations in `main`. Important symbols are `always_inline` `f`, `main`, and attribute `"no-inline-line-tables"`. Integration is frontend flag propagation into IR attributes and debug-location selection; risk is mismatched driver/frontend behavior.
