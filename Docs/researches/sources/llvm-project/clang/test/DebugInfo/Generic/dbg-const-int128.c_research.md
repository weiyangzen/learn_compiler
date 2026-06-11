# Research: sources/llvm-project/clang/test/DebugInfo/Generic/dbg-const-int128.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/dbg-const-int128.c`
Purpose: ensures a referenced static `__uint128_t` constant global is emitted without an `expr:` constant-value encoding in debug info. Important symbols are `ro`, `foo`, `bar`, and the negative `CHECK-NOT: expr:`. Integration is global constant debug-value emission for wide integers across ELF and XCOFF; risk is policy changes for constant folding into `DIGlobalVariableExpression`.
