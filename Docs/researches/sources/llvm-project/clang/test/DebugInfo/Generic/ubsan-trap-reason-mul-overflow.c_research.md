# Research: sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-mul-overflow.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/ubsan-trap-reason-mul-overflow.c`
Purpose: analogous to add/sub tests but for signed and unsigned multiplication overflow, with detailed and basic message modes. Important symbols are `smul_overflow` and `mul_overflow`, both reason code `12`. Integration is UBSan trap reason naming; risk is message-text churn.
