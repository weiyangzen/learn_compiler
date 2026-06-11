# Research: sources/llvm-project/clang/test/Sema/format-strings-nonnull.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-nonnull.c`
Purpose: exercises `-Wnonnull` on C23 `printf`/`scanf` families and Clang builtins when null format or destination arguments are passed. Important symbols/config: local libc-style declarations, `NULL`, `nullptr`, `va_list`, and two `RUN` lines including `-fexperimental-new-constant-interpreter`; integration role is Sema coverage for nonnull attributes inferred on format APIs; risk/study note: this file is sensitive to C23 null pointer spellings and to which parameters Clang marks non-null.
