# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced.c`
Purpose: baseline aggregate coercion tests for multi-field pointer structs and single-field integer structs. Important symbols are `Struct`, `Int`, `get`, `getInt`, `test`, and `test2`. Integration is key-instruction grouping over `extractvalue` + stores or direct scalar coercion; risk is ABI-dependent IR changes.
