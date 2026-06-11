# Research: sources/llvm-project/clang/test/Sema/function-ptr.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/function-ptr.c`
Purpose: warns on conversions between `void *` and function pointers under pedantic mode. Important symbols/config: typedef `unary_int_func`, global `func`, and assignments/return through `void *`; integration role is pointer-kind diagnostic coverage; risk/study note: this is C-only permissive behavior with warnings, not C++ hard rejection.
