# Research: sources/llvm-project/clang/test/CodeGen/24-bit.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/24-bit.c`
Purpose: ABI regression for passing a union containing bitfields/shorts as an argument. Important symbol is static union `ibt15`; check expects a 32-bit load before calling `callee_ibt0f`.
