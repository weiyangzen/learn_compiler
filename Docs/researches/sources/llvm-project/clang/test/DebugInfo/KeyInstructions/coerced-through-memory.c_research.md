# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced-through-memory.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced-through-memory.c`
Purpose: checks returns coerced through a temporary memory buffer annotate the user-visible memcpy but not the intermediate temporary store. Important symbols are struct `S`, `getS`, and `tmp.coerce`. Integration is ABI lowering with copy-through-memory and key-instruction filtering; risk is backend ABI changes.
