# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-sub-overflow.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-sub-overflow.c`
Purpose: multiplication/addition companion for subtraction overflow, checking detailed vs basic trap-message modes with reason `21`. Important symbols are `ssub_overflow` and `sub_overflow`. Integration is same UBSan reason-annotation pipeline; risk is string churn.
