# Research: sources/llvm-project/clang/test/DebugInfo/Generic/block-vars.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/block-vars.c`
Purpose: ensures block invoke functions keep debug info for the synthetic block descriptor parameter, and shows optimized builds may replace metadata-only uses with `poison`. Key items are `__f_block_invoke`, `.block_descriptor`, and `CHECK` vs `CHECK-OPT`. Integration is between block codegen, `dbg_declare/dbg_value`, and LLVM optimization passes such as dead-arg elimination; risk is sensitivity to IR canonicalization.
