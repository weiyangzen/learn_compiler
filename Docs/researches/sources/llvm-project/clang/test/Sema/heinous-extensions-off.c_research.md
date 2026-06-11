# Research: sources/llvm-project/clang/test/Sema/heinous-extensions-off.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/heinous-extensions-off.c`
Purpose: verifies invalid casts used as inline-asm lvalues are hard errors when the GNU compatibility relaxation is not enabled. Important symbols/config: two asm operands with casted expressions in memory/output positions; integration role is asm operand lvalue validation; risk/study note: this pairs with the next file to pin warning-vs-error mode differences.
