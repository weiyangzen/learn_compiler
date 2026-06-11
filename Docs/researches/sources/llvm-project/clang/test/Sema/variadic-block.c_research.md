# Research: sources/llvm-project/clang/test/Sema/variadic-block.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/variadic-block.c`
- Purpose: positive end-to-end check that Objective-C/C blocks can be variadic and use standard `va_list` APIs correctly.
- Important symbols/configuration: block `addthem` parses a format string and accumulates `int`, `double`, and promoted `char` arguments.
- Dependencies/integration: `-fblocks`, includes `<stdarg.h>`.
- Risks/study notes: functional sample rather than pure negative test; good reference for variadic block syntax.
