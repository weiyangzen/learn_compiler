# Research: sources/llvm-project/clang/test/Sema/init-ref-c.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/init-ref-c.c`
Purpose: no-crash regression around binding an invalid argument to `__builtin_va_end` in C mode. Important symbols/config: ARM triple, empty struct, and expected reference-binding-style error wording; integration role is builtin argument checking and error recovery; risk/study note: notable because the diagnostic text mentions C++-style reference semantics from builtin lowering.
