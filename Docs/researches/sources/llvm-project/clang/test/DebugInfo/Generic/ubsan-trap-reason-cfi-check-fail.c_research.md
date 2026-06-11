# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-cfi-check-fail.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-cfi-check-fail.c`
Purpose: checks an invalid CFI indirect call traps with reason `2` and message `Control flow integrity check failed`. Important symbols are `fp_t`, `good`, `bad`, and `cfi_trigger`. Integration is CFI trap-mode annotation into debug info; risk is exact message/subprogram naming.
