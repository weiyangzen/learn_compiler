# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced-packed.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced-packed.c`
Purpose: checks aggregate return coercion to packed integer payload (`i40`) still gets call/store key-instruction grouping. Important symbols are packed struct `S`, `getS`, and `f()`. Integration is ABI coercion handling in key-instruction annotation; risk is target ABI dependence.
