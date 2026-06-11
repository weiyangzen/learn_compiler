# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtins-bcd-transform.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtins-bcd-transform.c`
Purpose: negative range tests for BCD transform builtins `national2packed`, `packed2zoned`, and `zoned2packed`. Important pattern is passing `2` and `-1` to mode arguments that accept only a small range. Role: compact builtin immediate-range coverage.
