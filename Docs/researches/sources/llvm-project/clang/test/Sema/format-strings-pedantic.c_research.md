# Research: sources/llvm-project/clang/test/Sema/format-strings-pedantic.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-pedantic.c`
Purpose: checks `-Wformat-pedantic` behavior for `%p` argument typing across C, Objective-C, C++, and C23 modes. Important symbols/config: `__attribute__((format(printf, 1, 2)))`, Objective-C block and `id` cases, and `nullptr` gated by `__is_identifier`; integration role is pedantic-format coverage rather than general format validation; risk/study note: `%p` is treated narrowly as `void *`, so this catches portability rules that looser compilers may accept.
