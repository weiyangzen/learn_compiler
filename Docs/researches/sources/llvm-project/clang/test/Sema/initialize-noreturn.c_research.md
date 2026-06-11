# Research: sources/llvm-project/clang/test/Sema/initialize-noreturn.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/initialize-noreturn.c`
Purpose: checks compatibility of function pointers when `noreturn` is part of the function type, both with and without prototypes. Important symbols/config: typedefs `Fn_noret`, `Fn_ret`, `Fn_noret_noproto`, `Fn_ret_noproto`, and assignments from `foo` / `foo_noret`; integration role is function ext-info compatibility in initialization; risk/study note: `noreturn` on the pointee type matters for assignment validity here.
