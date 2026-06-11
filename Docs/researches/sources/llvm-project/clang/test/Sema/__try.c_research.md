# Research: sources/llvm-project/clang/test/Sema/__try.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/__try.c`
Purpose: extensive parser/sema coverage for MS/Borland SEH extensions. Important symbols are `__try`, `__except`, `__finally`, `__leave`, and the pseudo-builtins `__exception_code`, `__exception_info`, `__abnormal_termination`, including their macro aliases. Role: validates structure parsing, scope rules, where SEH helpers may be called, and warnings for control flow that jumps out of `__finally`; main risk is high sensitivity to parser recovery details.
