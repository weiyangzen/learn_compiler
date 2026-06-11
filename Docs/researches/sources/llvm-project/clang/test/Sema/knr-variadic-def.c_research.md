# Research: sources/llvm-project/clang/test/Sema/knr-variadic-def.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/knr-variadic-def.c`
Purpose: checks old-style variadic-looking definitions, `va_start` usage, and deprecation diagnostics for prototype-less declarations/definitions. Important symbols/config: `test(fmt)` using `va_list`, `exit()` without prototype, and K&R `main(argc, argv)`; integration role is legacy C parsing plus varargs support; risk/study note: `test` is declared variadic but defined old-style, which is the interesting compatibility case.
