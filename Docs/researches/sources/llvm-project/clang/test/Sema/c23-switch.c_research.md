# Research: sources/llvm-project/clang/test/Sema/c23-switch.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c23-switch.c`
Purpose: ensure `auto`/`__auto_type` deduction preserves enum type sufficiently for `-Wswitch` exhaustiveness in C23. `test1`–`test3` all build a value from `E0` and switch over it, expecting the unhandled-enum-value warning. Integration role: this ties new C23 type-deduction syntax back into existing switch-analysis diagnostics. Study note: the subtle point is that flow through `__auto_type` variables should not decay into plain integer handling.
