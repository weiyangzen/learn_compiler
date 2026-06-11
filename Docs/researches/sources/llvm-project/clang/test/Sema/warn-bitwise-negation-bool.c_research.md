# Research: sources/llvm-project/clang/test/Sema/warn-bitwise-negation-bool.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-bitwise-negation-bool.c`
- Purpose: verifies warnings and fix-its for `~` applied to boolean expressions.
- Important symbols: `boolean` typedef and `test(boolean b, int i)` with both assignment-to-bool and assignment-to-int cases.
- Dependencies/integration: run in C and C++; fix-it replaces `~` with `!`.
- Risks/study notes: the warning text differs depending on whether the result is known to be always true in context or merely suspicious.
