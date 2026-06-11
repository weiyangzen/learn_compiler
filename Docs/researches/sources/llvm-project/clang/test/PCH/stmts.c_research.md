# Research: sources/llvm-project/clang/test/PCH/stmts.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/stmts.c`
Consumer for `stmts.h`, used to ensure rich statement bodies can be deserialized and code-generated from PCH. It calls `f0`, `f1`, `what_is_my_name`, `computed_goto`, and `weird_max`, which together cover GNU computed goto, VLAs, statement expressions, `__func__`, and ordinary control flow. Risk is statement-body corruption post-PCH.
