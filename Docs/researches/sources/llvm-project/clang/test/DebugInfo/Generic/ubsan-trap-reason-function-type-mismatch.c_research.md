# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-function-type-mismatch.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-function-type-mismatch.c`
Purpose: validates function-type mismatch traps use reason `6` and emit the expected artificial message frame. Important symbols are `target`, `function_type_mismatch`, and casted `fp_int`. Integration is sanitizer function-call signature checking; risk is message naming.
