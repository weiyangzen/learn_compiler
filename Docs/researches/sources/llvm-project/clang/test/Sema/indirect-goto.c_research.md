# Research: sources/llvm-project/clang/test/Sema/indirect-goto.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/indirect-goto.c`
Purpose: validates operand typing for GNU indirect `goto *expr`. Important symbols/config: legal label-address pointer `&&l1`, illegal `goto *x` where `x` is a struct, and integer-to-pointer case `goto *y`; integration role is GNU extension semantic checking; risk/study note: compact but directly tied to CFG-lowering assumptions.
